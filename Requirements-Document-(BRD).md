# Transport Management System (TMS) — Business Requirements Document (BRD)

Last updated: 2025-12-09  
Repository: DevAndroidHema/TMS (TMS Doc) — Wiki enabled

## 1. Executive Summary
This document defines the business requirements for the Transport Management System (TMS). It captures business goals, scope, stakeholders, key features, user stories, acceptance criteria, data entities, non-functional requirements, constraints, risks, and open questions — written to be pasted into the repository Wiki as the canonical BRD.

Goals:
- Provide an end-to-end solution to plan, schedule, dispatch, track, and bill freight movements.
 - Reduce manual coordination overhead and exceptions.
 - Improve dispatcher productivity, carrier utilization, and on-time delivery rates.

Success metrics:
- 20% reduction in manual scheduling time within 6 months.
- 15% improvement in on-time deliveries within 9 months.
- Real-time visibility for >95% of active shipments.

## 2. Background & Context
The organization requires a digital TMS to replace spreadsheets and fragmented communication channels. The system must support multiple shipment types (LTL, FTL, parcel), integrate with mobile driver apps, and provide APIs for ERP/WMS and carrier partners.

Assumptions:
- Users have internet access and modern browsers on desktop; drivers have Android devices.
- Integration endpoints (ERP, carrier EDI/API) may vary in capability.
- Initial scope limited to domestic routes; international support is future scope.

## 3. Scope
In scope:
- Core shipment creation, tendering, dispatch, tracking, and invoicing.
- Role-based access (Admin, Dispatcher, Driver, Carrier, Finance, Customer).
- Mobile driver interface for status updates, POD capture (photo/signature), and navigation links.
- Basic route optimization and ETA calculation.
- APIs for shipment creation, status updates, and invoice export.
- Audit trail and reporting (shipment KPIs, exceptions, utilization).

Out of scope (initial release):
- Complex multimodal optimization (rail/sea).
- Advanced freight rate negotiation engine.
- Full EDI 210/214 implementations beyond basic mapping.
- Carrier portal beyond API/webhooks.

## 4. Stakeholders
- Business Owner: Logistics Manager
- Primary Users: Dispatchers, Logistics Coordinators
- Drivers: Mobile users performing deliveries
- Finance: Invoice reconciliation and billing
- IT/Integrations: ERP/WMS integration owners
- Customers: Shipment requesters who view status and invoices

## 5. Personas
- Dispatcher Dana: creates shipments, assigns vehicles/drivers, monitors status.
- Driver Dev: updates statuses, captures PODs, views assigned stops.
- Finance Fran: runs invoice reports and reconciles carrier bills.
- Customer Carl: requests shipments and checks delivery status.

## 6. User Journeys / High-level Workflows
1. Shipment Request -> Dispatcher creates shipment (or via API) -> Tender to carrier -> Assign vehicle/driver -> Driver accepts -> Pickup -> In-transit updates -> Delivery with POD -> Invoice generation -> Customer invoice/notification.
2. Exception flow: delay > threshold -> system creates exception alert -> Dispatcher resolves (reassign or notify customer) -> Record in audit.

## 7. Functional Requirements (IDed)
FR-001 — Shipment Creation
- The system SHALL allow a user or external system to create a shipment with origin, destination, items, weight, dimensions, required delivery window, and special instructions.
- Priority: Must
- Acceptance: Shipment created and appears in dispatcher queue with unique tracking number.

FR-002 — Rate & Tender
- The system SHALL store carrier rates and cost rules and allow tendering shipments to carriers via API or email.
- Priority: Must
- Acceptance: Tender sent; carrier response (accepted/rejected) recorded.

FR-003 — Dispatch & Assignment
- The system SHALL allow assignment of shipments to drivers/vehicles and provide re-assignment capabilities.
- Priority: Must
- Acceptance: Assigned shipment displayed on driver mobile app.

FR-004 — Mobile Driver Updates
- The system SHALL provide driver status updates (Accepted, En Route, Arrived, Picked Up, Delivered, Exception) and support POD capture (photo and signature).
- Priority: Must
- Acceptance: Status updates and PODs visible in dispatcher UI and attached to shipment records.

FR-005 — Real-time Tracking & ETA
- The system SHALL compute ETA based on route distance, scheduled stops, and live status; allow optional GPS tracking.
- Priority: Should
- Acceptance: Dispatcher and customer see ETA updated when status changes or location updates arrive.

FR-006 — Billing & Invoicing
- The system SHALL generate invoices from completed shipments including line items, taxes, surcharges, and adjustments. Exports to CSV/PDF.
- Priority: Must
- Acceptance: Invoice produced and downloadable; totals match shipment cost rules.

FR-007 — Reporting & Dashboards
- The system SHALL provide dashboards for on-time performance, utilization, open shipments, and exceptions, and allow report exports.
- Priority: Should
- Acceptance: Reports generated for specified date ranges and exported as CSV/PDF.

FR-008 — Audit Trail & Security
- The system SHALL log user actions (create, update, delete) with timestamp, user, and IP.
- Priority: Must
- Acceptance: Audit entries exist for CRUD operations on shipments.

FR-009 — API & Integrations
- The system SHALL expose RESTful APIs for shipment lifecycle (create, update, status), webhook notifications for critical events, and authentication via OAuth2 or API keys.
- Priority: Must
- Acceptance: API endpoints respond per specification with sample payloads; webhook deliveries retried on transient failure.

FR-010 — Exception Management
- The system SHALL detect exceptions (delays, missed windows) and notify stakeholders via in-app alerts and email.
- Priority: Must
- Acceptance: Exception ticket created automatically when rule triggered.

FR-011 — User & Role Management
- The system SHALL permit role-based access control; Admin can create users and assign roles.
- Priority: Must
- Acceptance: Roles restrict UI and API access; test case verifies role limitation.

## 8. Non-Functional Requirements
NFR-001 — Availability
- 99.5% uptime during business hours; planned maintenance windows announced.

NFR-002 — Performance
- UI pages load under 2s for typical views (<500 records). API call latency <300ms median.

NFR-003 — Scalability
- System should scale horizontally for web/API layers. Initial capacity: 500 concurrent users, 10,000 shipments/month.

NFR-004 — Security
- TLS for all transport, password hashing (bcrypt/Argon2), role-based authorization, input validation, OWASP top 10 protections.

NFR-005 — Data Retention & Compliance
- Retain shipment records for at least 7 years for audit. Support data export for compliance. GDPR/PII handling: minimize sensitive storage.

NFR-006 — Reliability
- Webhooks: at-least-once delivery with idempotency keys. Background jobs retried with exponential backoff.

NFR-007 — Internationalization
- Support locale/date formatting; initial UI in English.

## 9. Data Model (Core Entities)
- Shipment { id, tracking_number, origin, destination, pickup_window, delivery_window, items[], weight, volume, status, assigned_driver_id, assigned_vehicle_id, tendered_carrier_id, created_by, created_at, updated_at }
- Driver { id, name, phone, license, device_info, status }
- Vehicle { id, capacity, type, registration, status }
- Carrier { id, name, contact_info, rate_cards[] }
- Invoice { id, shipment_id, invoice_number, line_items[], total, tax, status }
- Event/Audit { id, shipment_id, event_type, description, user_id, timestamp }
- LocationPing { id, driver_id, lat, lon, timestamp }

Provide ERD in Appendix (link or embed later).

## 10. APIs (high level)
- POST /api/v1/shipments — Create shipment (payload includes items, dims, docs)
- GET /api/v1/shipments/{id} — Retrieve shipment + events
- PATCH /api/v1/shipments/{id}/status — Update status (driver or system)
- POST /api/v1/webhooks — Register webhook endpoint (admin)
- POST /api/v1/shipments/{id}/pod — Upload POD (photo/signature)
- GET /api/v1/reports/{type}?from=&to= — Reports export

Auth: OAuth2 client_credentials for integrations; JWT for user sessions; API keys for partners with scoped permissions.

Idempotency: All write endpoints accept an Idempotency-Key header.

Webhook retry policy: 3 retries with exponential backoff; events marked delivered if 2xx returned.

Sample payloads and schema to be included in Implementation spec.

## 11. Acceptance Criteria & Test Cases (examples)
- AC-001: Create Shipment — Given valid payload, when POST /shipments, then response 201 with tracking number and dispatcher queue shows new shipment.
- AC-002: Driver POD Upload — Given assigned driver, when driver uploads POD, then shipment status becomes Delivered and POD accessible from UI.
- AC-003: Exception Notification — Given shipment delayed > threshold, when threshold exceeded, then exception created and email sent to dispatcher.
- AC-004: API Authorization — Given invalid token, API returns 401 for protected endpoints.

Include automated test coverage for all FRs.

## 12. UI/UX (screens & components)
Primary screens:
- Dashboard (KPIs, open shipments, exceptions)
- Shipment List & Filters
- Shipment Detail (timeline, documents, events)
- Dispatch Board (map + schedule)
- Driver Mobile App (accept/decline, status updates, POD capture)
- Carrier Tender Console (basic acceptance/rejection)

Design notes:
- Mobile-first for driver flows; desktop-first for dispatch.
- Accessible (WCAG AA) where feasible.

## 13. Reporting & KPIs
- On-time delivery rate (OTD)
- Average handling time per shipment
- Carrier acceptance rate
- Utilization per vehicle/driver
- Exceptions per 100 shipments

Reports: scheduled (daily/weekly) and ad-hoc.

## 14. Risks & Mitigations
- Risk: Carrier APIs inconsistent — Mitigation: build adapter layer and retry/backoff logic.
- Risk: Driver devices offline — Mitigation: mobile app with local queue and sync.
- Risk: Data privacy/compliance — Mitigation: PII minimization, encryption at rest, role policies.

## 15. Constraints
- Budget and timeline limit feature set for MVP.
- Integration partner capabilities vary (some only email/CSV).

## 16. Open Questions (requires business decisions)
- Which carriers will be integrated in MVP? (Top 3 priority)
- SLA for real-time location updates (polling vs push)?
- Pricing/rate rule complexity expected for invoice calculation?
- Required languages/locales for initial release?

## 17. Glossary
- POD: Proof of Delivery
- LTL: Less-than-Truckload
- FTL: Full Truck Load
- ETA: Estimated Time of Arrival
- KPI: Key Performance Indicator

## 18. Appendix
- Wireframes: (link to design assets — add links here)
- Sample API JSON schemas: (to be added to Implementation Doc)
- Sample DB schema: (ERD link or image)
- Change log and versioning: Maintain a changelog in the Wiki to record BRD updates.

---

If you'd like, I can:
- provide the API JSON schemas, example requests/responses for the endpoints listed;
- create the Driver Mobile flow screens and example payloads for POD and location pings;
- prepare an implementation backlog with prioritized user stories and estimated story points.
