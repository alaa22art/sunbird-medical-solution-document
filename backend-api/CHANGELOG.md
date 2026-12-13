# Changelog

Every change to what the frontend can call. **BREAKING** marks changes that need a frontend
update. Dates are release dates (merge to `main`, deployed to Render).

## v1.1 — 9 Dec 2026 (EMR sprint 1)

No Core endpoint changed. Docs: [v1.1](v1.1/README.md).

### Added — EMR (screens)

| Endpoint | Permission | Notes |
|---|---|---|
| `POST /api/v1/emr/patients` | `PATIENT_MGMT_CREATE` | Register a patient (201; 409 `MRN_EXISTS`) |
| `GET /api/v1/emr/patients/mrn/{mrn}` | `PATIENT_MGMT_READ` | Patient by MRN, with contact and identifiers |
| `GET /api/v1/emr/patients/search?q=&page=&size=` | `PATIENT_MGMT_READ` | Paged search by MRN, national id, English or Arabic name |
| `PUT /api/v1/emr/patients/{rid}` | `PATIENT_MGMT_UPDATE` | Partial update; `version` required (409 `VERSION_CONFLICT`) |
| `GET /api/v1/emr/patients/{rid}/log` | `PATIENT_MGMT_READ` | Change history, newest first |
| `POST /api/v1/emr/encounters` | `ENCOUNTER_MGMT_CREATE` | Open an encounter (201; 409 `VISIT_NUMBER_EXISTS`; needs a branch) |
| `GET /api/v1/emr/patients/{rid}/encounters?page=&size=` | `ENCOUNTER_MGMT_READ` | Paged, newest first |
| `PATCH /api/v1/emr/encounters/{rid}/status` | `ENCOUNTER_MGMT_UPDATE` | PLANNED → ARRIVED → IN_PROGRESS → FINISHED; CANCELLED from PLANNED/ARRIVED |
| `GET /api/v1/emr/dashboard/summary?branchId=` | `EMR_DASHBOARD_READ` | Today's KPIs for the tenant and branch |
| `POST /api/v1/emr/dashboard/refresh` | `EMR_DASHBOARD_REFRESH` | Recompute and return today's KPIs |

### Added — FHIR R4 (external systems only)

`GET /fhir/metadata`, `GET /fhir/Patient/{id}`, `GET /fhir/Patient?identifier=&name=&birthdate=`,
`GET /fhir/Patient/{id}/_history`, `GET /fhir/Encounter/{id}`, `GET /fhir/Encounter?patient=`,
and `POST /fhir/Bundle` (validates, then answers 501 until EMR sprint 2). All under `/api/v1`.

### Other changes

- Permissions added: `ENCOUNTER_MGMT_CREATE/READ/UPDATE`, `EMR_DASHBOARD_READ/REFRESH`. The
  system NURSE role also got `PATIENT_MGMT_READ`. **Users must sign in again** to receive them.
- EMR responses use the envelope `{ success, code, message, data, timestamp, traceId }`; Core
  responses are unchanged. See the [integration guide](v1.1/integration-guide.md#3-response-formats-core-vs-emr).
- Swagger split into groups `core`, `emr`, `fhir` (`/api-docs/{group}`).
- Request collection for Bruno added ([v1.1/collection](v1.1/collection/)).

## v1.0 — 26 Oct 2026 (Core admin on Spring Boot)

The frontend switched from the NestJS backend to the Spring Boot backend. All 72 admin
endpoints keep the paths, fields, status codes and errors the frontend already used. Docs:
[v1.0](v1.0/README.md).

- Modules: auth (6), users (15), sessions (2), tenants (8), branches (6), groups (11), roles (9),
  modules (5), permissions (5), audit (3), security (1), dashboard (1).
- Added compared with NestJS: `GET /tenants/{id}/config` and `PUT /tenants/{id}/config/{key}`
  (the Config tab already called them).
