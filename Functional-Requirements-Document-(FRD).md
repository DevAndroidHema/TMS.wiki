# Transport Management System (TMS) — Functional Requirements Document (FRD)

Version: 1.0  
Date: 2025-12-09

Purpose
- Translate the BRD into detailed, implementable functional requirements for engineering, QA, and product.
- Provide clear acceptance criteria, API contracts, UI behaviors, error handling, data validation, and traceability to BRD FRs.

Scope
- Covers all FRs required for an MVP that satisfies BRD FR-001 through FR-011.
- Provides API contracts, UI flows, data validation rules, and testable acceptance criteria.

Audience
- Product Manager, Engineers (backend, frontend, mobile), QA, DevOps, Integration teams.

1. Glossary & Conventions
- Resource names are singular (Shipment, Driver).
- Status values use uppercase snake case (e.g., ACCEPTED, EN_ROUTE, DELIVERED).
- Timestamps are ISO-8601 UTC.
- All APIs return JSON and follow RESTful semantics; errors use standard HTTP codes and an envelope: { "error": { "code": "ERR_CODE", "message": "Human readable", "details": {} } }.

2. Functional Requirements (detailed)
Note: Each FR below maps to BRD FR IDs; the Traceability Matrix is in section 9.

FR-001 — Shipment Creation (detailed)
- Endpoint: POST /api/v1/shipments
- Auth: JWT for user, OAuth2/API key for integrations
- Required payload fields:
  - origin: { name, contact, address: { street, city, state, postal_code, country }, lat?, lon? }
  - destination: same as origin
  - items: [{ sku?, description, quantity, weight_kg, length_cm, width_cm, height_cm }]
  - total_weight_kg (calculated if omitted)
  - dimensions (optional consolidated)
  - pickup_window: { start_iso, end_iso } (optional)
  - delivery_window: { start_iso, end_iso } (optional)
  - service_level: ENUM [STANDARD, EXPRESS, SAME_DAY]
  - special_instructions: string
  - external_reference: string (idempotency key candidate)
- Validation:
  - origin.destination must be present and differ by address.
  - weight and dimensions must be positive numbers.
  - windows: start < end, within reasonable bounds (<30 days).
- Response 201:
  - { id, tracking_number, status: "CREATED", created_at, created_by, links: { self } }
- Error cases:
  - 400 — validation errors with field-level messages
  - 409 — duplicate external_reference with different payload
- UI: After POST success, show confirmation modal with tracking number and an option to "Assign/Dispatch now".

FR-002 — Rate & Tender
- Data model: RateCard { carrier_id, service_level, base_rate, per_kg, per_km, surcharges[] }
- UI: On shipment view, show estimated cost (cost preview) using RateCard if configured.
- Tender behaviour:
  - POST /api/v1/shipments/{id}/tender
  - Payload: { carrier_id, rate_offer_id?, tender_method: [API, EMAIL], note? }
  - If API: system calls carrier endpoint and awaits synchronous response (accept/reject). If asynchronous, carrier must reply via webhook.
  - Tender lifecycle states: TENDERED, ACCEPTED, REJECTED, EXPIRED.
- Acceptance: Tender recorded; timestamps and carrier response stored.

FR-003 — Dispatch & Assignment
- Endpoints:
  - POST /api/v1/shipments/{id}/assign — payload { driver_id, vehicle_id, scheduled_start_iso }
  - PATCH /api/v1/shipments/{id}/reassign — payload { driver_id?, vehicle_id?, reason }
- Rules:
  - Vehicle capacity validation (volume/weight).
  - Driver availability & hours-of-service check (configurable rule).
- Notifications:
  - On assign, create a notification and push to driver's device; driver sees assignment in mobile app.
- Acceptance: Assigned shipment visible to driver and dispatcher UI; assignment appears in timeline.

FR-004 — Mobile Driver Updates (Driver App API)
- Supported statuses:
  - ACCEPTED, EN_ROUTE, ARRIVED_AT_PICKUP, PICKED_UP, EN_ROUTE_TO_DELIVERY, ARRIVED_AT_DELIVERY, DELIVERED, EXCEPTION, CANCELED
- Endpoint: PATCH /api/v1/shipments/{id}/status
  - Payload: { status, timestamp_iso, location?: { lat, lon, accuracy_m }, note?, attachments?: [file_ids] }
  - Attachments: images (POD photos) and signatures (structured or image)
- POD upload:
  - POST /api/v1/shipments/{id}/pod
  - Payload: multipart/form-data with fields signature (image/svg or base64), photos[], signed_by, signed_at
- Idempotency and ordering:
  - Status updates carry sequence_number or timestamp; system rejects out-of-order updates older than last known.
- Offline behavior:
  - Driver app stores events locally with sequence and retries sync when network restored; server enforces idempotency keys.

FR-005 — Real-time Tracking & ETA
- Location pings:
  - POST /api/v1/drivers/{id}/location — { lat, lon, speed_kmh?, bearing?, recorded_at }
  - Location throttling policy: default ping every 60s while driving; configurable.
- ETA calculation:
  - Service computes ETA based on current position, remaining route distance (via map/routing provider), typical speed, and scheduled stops.
  - Provide confidence band and last_update timestamp.
- UI: Map visualization with current position marker and ETA on shipment detail and customer tracking.

FR-006 — Billing & Invoicing
- Invoice generation:
  - POST /api/v1/shipments/{id}/invoice or batch endpoint for completed shipments.
  - Invoice schema includes itemized charges, taxes, surcharges, adjustments, discounts, payment terms, and invoice_number.
- Exports: GET /api/v1/invoices/{id}/pdf and /csv
- Dispute handling: support invoice status transitions: DRAFT -> ISSUED -> PAID -> DISPUTED -> ADJUSTED -> CANCELED
- Reconciliation: provide CSV with line-level mapping to shipment events.

FR-007 — Reporting & Dashboards
- Endpoints:
  - GET /api/v1/reports/delivery-performance?from=&to=&group_by=
  - GET /api/v1/reports/utilization?from=&to=&vehicle_id?
- Scheduled reports:
  - Background jobs generate daily summaries and persist in report storage for 90 days (configurable) with link in UI.

FR-008 — Audit Trail & Security
- Every mutating operation creates an Event record: { event_type, resource_type, resource_id, user_id/system, ip_address, payload_diff, created_at }
- Audit viewing:
  - GET /api/v1/audits?resource_type=&resource_id=&from=&to=
- Security:
  - Role definitions: ADMIN, DISPATCHER, DRIVER, FINANCE, CARRIER, CUSTOMER.
  - RBAC enforced across UI and API; sensitive endpoints require ADMIN role.

FR-009 — API & Integrations (contracts & reliability)
- Auth:
  - OAuth2 client_credentials for machine-to-machine integrations
  - JWT with scopes for user sessions
  - API keys for partner carriers limited to specific endpoints
- Webhooks:
  - Events: SHIPMENT_CREATED, SHIPMENT_STATUS_UPDATED, TENDER_STATUS_CHANGED, INVOICE_ISSUED
  - Delivery semantics: at-least-once; include event_id; expect 2xx to mark delivered.
  - Retry: 3 attempts with exponential backoff; record last_attempt and status.

FR-010 — Exception Management
- Rules engine:
  - Configurable rules: e.g., if status != ARRIVED_AT_PICKUP and now > pickup_window.end + X mins => create EXCEPTION of type "LATE_PICKUP".
  - Notifications: In-app and email to subscribers (dispatcher, ops manager).
- Exception ticket model: { id, shipment_id, type, severity, created_by/system, assigned_to?, status, notes[] }

FR-011 — User & Role Management
- Endpoints:
  - POST /api/v1/users — create user (ADMIN only)
  - PATCH /api/v1/users/{id}/roles — update roles
  - POST /api/v1/auth/invite — send onboarding invite
- Password policies, MFA optional, session management (revoke tokens).

3. UI/UX Behavior & Wireframes (summary)
- Create shipment flow: form with autosave -> preview cost -> save draft or submit.
- Dispatch board: draggable assignments; map + list sync; conflict prevention (double-assign).
- Driver app: simple list of assigned stops, accept/decline, step-by-step checklist for each stop, POD capture screen.
- Customer tracking: minimal data—tracking number, current status, ETA, proof of delivery after completion.

4. Data Model / Schema (summary)
- Provide normalized SQL table suggestions and key indices:
  - shipments (PK id, tracking_number UNIQUE, status, origin_id, destination_id, created_by, created_at, updated_at, weight, volume)
  - addresses (PK id, name, street, city, state, postal_code, country, lat, lon)
  - drivers, vehicles, carriers, rate_cards, invoices, events, location_pings, attachments
- Indexes: shipments.tracking_number, shipments.status, events.resource_type+resource_id, location_pings.driver_id+recorded_at

5. API Examples (short)
- Create shipment (request):
  {
    "origin": { "name":"Warehouse A", "address": { "street":"1 Dock Rd", "city":"Toronto", "state":"ON", "postal_code":"M5V", "country":"CA" } },
    "destination": { "name":"Customer X", "address": { "street":"100 Main St", "city":"Ottawa", "state":"ON", "postal_code":"K1A", "country":"CA" } },
    "items":[{ "description":"Widgets", "quantity":10, "weight_kg":5 }]
  }
- Response:
  {
    "id":"sh_0001",
    "tracking_number":"TMS-20251209-0001",
    "status":"CREATED",
    "created_at":"2025-12-09T10:00:00Z"
  }

- Driver status update (request):
  PATCH /api/v1/shipments/sh_0001/status
  {
    "status":"PICKED_UP",
    "timestamp":"2025-12-09T12:13:00Z",
    "location": {"lat":43.65,"lon":-79.38}
  }

6. Acceptance Criteria & Test Cases (detailed)
- For each FR we include at least 3 automated tests: success path, validation error, and authorization failure.
- Example: FR-001 tests:
  - TC-001: valid create -> 201 and tracking_number present
  - TC-002: missing destination -> 400 with field error
  - TC-003: unauthenticated -> 401

7. Error Handling & Observability
- Define error codes (ERR_VALIDATION, ERR_AUTH, ERR_NOT_FOUND, ERR_CONFLICT, ERR_RATE_LIMIT).
- Metrics to emit: shipments.created, shipments.status_changes, webhooks.sent, webhooks.failed, api.latency.p50/p95.
- Alerts: webhook failure rate > 5% in 10 min; worker queue depth > threshold.

8. Non-Functional Requirements (reference from BRD)
- Include performance SLOs, retention policies, security controls, and deployment constraints. See BRD NFR section; FRD enforces specific thresholds.

9. Traceability Matrix (mapping)
- BRD FR-001 -> FRD FR-001 (Shipment Creation)
- BRD FR-002 -> FRD FR-002 (Rate & Tender)
- BRD FR-003 -> FRD FR-003 (Dispatch & Assignment)
- BRD FR-004 -> FRD FR-004 (Mobile Driver Updates)
- BRD FR-005 -> FRD FR-005 (Real-time Tracking & ETA)
- BRD FR-006 -> FRD FR-006 (Billing & Invoicing)
- BRD FR-007 -> FRD FR-007 (Reporting & Dashboards)
- BRD FR-008 -> FRD FR-008 (Audit Trail & Security)
- BRD FR-009 -> FRD FR-009 (API & Integrations)
- BRD FR-010 -> FRD FR-010 (Exception Management)
- BRD FR-011 -> FRD FR-011 (User & Role Management)

10. Implementation Notes & Prioritization
- MVP Priority (Must): FR-001, FR-003, FR-004, FR-006 (basic), FR-008, FR-009 (basic)
- Next Iteration (Should): FR-005 (ETA & tracking), FR-007 (advanced reporting), FR-002 (complex rate engine)
- Critical integrations: Carrier API adapters and Driver Mobile app are high dependency items.

11. Testing & QA Strategy
- API contract tests (contract-first approach, use OpenAPI).
- End-to-end tests for shipment lifecycle using test harness that simulates driver device events.
- Load tests for key API endpoints (create shipment, status update, location ping).
- Security scans and threat modeling.

12. Deployment & Operational Considerations
- Rolling deployment for APIs; feature flags for driver flows.
- Backwards-compatible API versioning (v1).
- Database migrations using controlled, rollback-capable scripts.
- Monitoring dashboards and alerting.

13. Open Questions (requires product decisions)
- Which carriers and routing providers to integrate first?
- SLA for webhook delivery and retention of failed events?
- Customer self-service permissions for invoice views and partial refunds?

Appendix
- OpenAPI 3.0 spec: (to be added)
- Sequence diagrams for shipment lifecycle: (to be added)
- Wireframe links and ERD: (to be added)

Change Log
- 1.0 — Initial FRD drafted from BRD (2025-12-09)

---

If you want, I can:
- generate an OpenAPI spec for all endpoints in this FRD,
- create automation-friendly test vectors and a Postman collection, or
- draft the wiki page and open a pull request with this FRD file added to the repository.