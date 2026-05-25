# Encounter Backend Specification

## Purpose
Provide a clear, implementable backend specification for the Clinical Encounter feature so frontend and backend work can proceed in parallel.

---

**Overview**
- **Goal:** Implement a reliable, auditable, and performant Encounter service that stores clinical encounters (visits), observations, prescriptions, orders, and notes.
- **Scope:** Core CRUD, listing/filtering, relationships to Patient and Provider, auditing/versioning, basic business validation, and realtime notifications for updates.

**Assumptions**
- System uses REST JSON APIs for CRUD and optionally WebSockets (or server-sent events) for realtime updates.
- Auth handled by existing identity service (JWT/OAuth2 bearer tokens).
- DB is relational (Postgres recommended). If using NoSQL, map types accordingly.

**Primary Entities**
- `Encounter` (visit/session)
- `Patient` (existing system entity)
- `Provider` (existing system entity)
- `Observation` (vitals, measurements)
- `Diagnosis` (coded diagnoses)
- `Prescription` (medications)
- `TestOrder` (lab/imaging orders)
- `Note` (free-text notes)
- `Attachment` (files, PDFs, images)

---

**Database Schema (recommended)**
Use Postgres with UUID primary keys and timestamps.

- encounters
  - id UUID PK
  - patient_id UUID FK -> patients(id)
  - provider_id UUID FK -> providers(id)
  - status TEXT (enum: draft, in_progress, completed, cancelled)
  - type TEXT (enum: consultation, follow_up, telehealth, emergency)
  - start_at TIMESTAMP WITH TIME ZONE
  - end_at TIMESTAMP WITH TIME ZONE
  - location TEXT
  - reason TEXT
  - created_by UUID
  - updated_by UUID
  - created_at TIMESTAMP
  - updated_at TIMESTAMP
  - deleted_at TIMESTAMP NULLABLE
  - version INT DEFAULT 1

- observations
  - id UUID PK
  - encounter_id UUID FK -> encounters(id)
  - code TEXT (LOINC/SNOMED code optional)
  - value TEXT
  - unit TEXT
  - measured_at TIMESTAMP
  - notes TEXT
  - created_at, updated_at

- diagnoses
  - id UUID
  - encounter_id UUID
  - code TEXT (ICD-10)
  - description TEXT
  - primary BOOLEAN

- prescriptions
  - id UUID
  - encounter_id UUID
  - medication_name TEXT
  - dosing TEXT
  - frequency TEXT
  - duration TEXT
  - instructions TEXT
  - status TEXT (active, stopped, completed)

- test_orders
  - id UUID
  - encounter_id UUID
  - test_code TEXT
  - test_name TEXT
  - priority TEXT
  - status TEXT (ordered, collected, completed, cancelled)

- notes
  - id UUID
  - encounter_id UUID
  - author_id UUID
  - content TEXT
  - type TEXT (progress, checklist, discharge)

- attachments
  - id UUID
  - encounter_id UUID
  - filename TEXT
  - url TEXT
  - content_type TEXT
  - uploaded_by UUID

Indexes:
- Index on `patient_id` and `provider_id` on encounters
- Index on `status`, `start_at` for queries
- Full-text index on `notes.content` if required

---

**API Design (REST)**
Base path: `/api/v1/encounters`

1) Create Encounter
- POST `/api/v1/encounters`
- Auth: Bearer token
- Body (example):
```json
{
  "patientId": "uuid",
  "providerId": "uuid",
  "type": "consultation",
  "status": "draft",
  "startAt": "2026-05-25T10:00:00Z",
  "reason": "Follow-up: BP"
}
```
- Response: `201 Created` with full `Encounter` JSON

2) Get Encounter
- GET `/api/v1/encounters/{id}`
- Response: `200 OK` with encounter object including nested arrays: `observations`, `diagnoses`, `prescriptions`, `testOrders`, `notes`, `attachments`.

3) Update Encounter
- PUT `/api/v1/encounters/{id}` (replace) or PATCH `/api/v1/encounters/{id}` (partial)
- Body: partial or full resource
- Validation: cannot change patientId once persisted (unless admin), version checked for optimistic concurrency
- Response: `200 OK` with updated resource

4) Delete Encounter (soft delete)
- DELETE `/api/v1/encounters/{id}`
- Soft delete: set `deleted_at`
- Response: `204 No Content`

5) List / Search Encounters
- GET `/api/v1/encounters?patientId=...&providerId=...&status=...&from=...&to=...&page=1&pageSize=25&sort=startAt:desc`
- Response: paginated list with metadata (total, page, pageSize)

6) Sub-resources (CRUD)
- POST `/api/v1/encounters/{id}/observations`
- POST `/api/v1/encounters/{id}/diagnoses`
- POST `/api/v1/encounters/{id}/prescriptions`
- POST `/api/v1/encounters/{id}/test-orders`
- POST `/api/v1/encounters/{id}/notes`
- DELETE and PATCH support for each subresource

7) Attachments
- POST `/api/v1/encounters/{id}/attachments` (multipart/form-data) or return pre-signed S3 URL
- GET `/api/v1/encounters/{id}/attachments/{attachmentId}`

**Payload Shape (Encounter)**
```json
{
  "id": "uuid",
  "patientId": "uuid",
  "providerId": "uuid",
  "type": "consultation",
  "status": "completed",
  "startAt": "2026-05-25T10:00:00Z",
  "endAt": "2026-05-25T10:30:00Z",
  "reason": "Routine check",
  "observations": [{ "id": "uuid", "code": "8480-6", "value": "120/80", "unit": "mmHg" }],
  "diagnoses": [{ "id": "uuid", "code": "I10", "description": "Hypertension" }],
  "prescriptions": [],
  "notes": [{ "id": "uuid", "authorId": "uuid", "content": "Patient stable." }],
  "createdAt": "2026-05-25T09:58:00Z",
  "updatedAt": "2026-05-25T10:30:00Z",
  "version": 2
}
```

**Validation Rules**
- `patientId` required and must reference existing patient
- `providerId` required for billed encounters
- `startAt` required, `endAt` must be after `startAt` if present
- `status` must be valid enum
- Limit size of `notes.content` (e.g., 20k chars)

**Authorization Rules**
- Role-based access: `clinician`, `reception`, `billing`, `admin`
- Clinician: create/read/update encounters for assigned patients, add notes/observations
- Reception: create encounter (scheduling) but limited write access to clinical notes
- Billing: read encounters and linked billing fields
- Admin: full access
- Use scopes in JWT: e.g., `encounter.read`, `encounter.write`, `encounter.delete`

**Auditing & Versioning**
- Track `created_by`, `updated_by`, `version` on encounters
- Write an `encounter_audit` table to store diffs or full snapshot on each update
- Soft-delete rather than hard-delete for audit trail

**Concurrency**
- Optimistic locking via `version` integer: API accepts `If-Match` with ETag or `version` in payload; update only if matches

**Events & Realtime**
- Emit domain events to message bus (e.g., `encounter.created`, `encounter.updated`, `encounter.completed`) for billing, notifications, analytics
- Optionally push to WebSocket channels: `encounter:{id}` or `patient:{patientId}`

**Error Handling & Status Codes**
- 200 OK: successful GET/PUT/PATCH
- 201 Created: successful POST
- 204 No Content: successful DELETE
- 400 Bad Request: validation error (return structured problem details)
- 401 Unauthorized: missing or invalid token
- 403 Forbidden: insufficient scopes/roles
- 404 Not Found: resource not found
- 409 Conflict: version/optimistic locking failure
- 500 Internal Server Error: unexpected

Error response example:
```json
{ "status": 400, "error": "ValidationError", "message": "patientId is required", "fields": { "patientId": "required" } }
```

**Testing Strategy**
- Unit tests for validators and domain logic
- Integration tests for endpoints using test DB (Docker Postgres) with transactional rollbacks
- Contract tests for subresource behavior (prescriptions, orders)
- End-to-end smoke test covering create -> update -> complete flow

**Migrations & Seeds**
- Use a migration tool (Flyway, Liquibase, or Knex/TypeORM migrations)
- Seed small dataset: 2 patients, 2 providers, sample encounter with observations

**Performance & Scaling Notes**
- Use pagination for list endpoints, default `pageSize=25`, max `100`
- Denormalize frequently-read aggregates if needed (e.g., lastEncounterAt on patient)
- Archive old encounters to separate table/partition if very large
- Ensure indexes on patient_id + start_at

**Operational Concerns**
- Logging: structured JSON logs with request id, user id, trace id
- Monitoring: key metrics (encounters/sec, avg latency, error rate)
- Backups: include encounter tables in regular DB backups
- Retention: follow local laws for health records retention

**Frontend Integration Notes**
- When creating encounter from scheduler, create in `draft` status and allow clinician to add observations and then `complete`.
- For optimistic UI updates: create a local temporary id and reconcile after server response.
- Provide endpoints for partial saves (PATCH) so the UI can autosave notes.
- Use websockets or server-sent events to update open patient screens when encounter is updated by others.

**OpenAPI / Example Paths**
- Provide an OpenAPI v3 document (generate from code or write minimal YAML) to feed to frontend and Postman.

**Deliverables for Backend Sprint (recommended)**
- Implement DB migrations for all tables
- Implement CRUD endpoints for `encounters` and subresources
- Implement authentication middleware + role checks
- Implement audit logging (simple snapshot table)
- Add integration tests and Postman collection
- Add OpenAPI spec in repo: `/docs/openapi/encounter.yaml`

---

If you'd like, I can:
- Generate a ready-to-use SQL migration file for Postgres.
- Produce an OpenAPI v3 YAML for these endpoints.
- Create a small Postman collection JSON for quick manual testing.