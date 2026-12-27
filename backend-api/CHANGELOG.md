# Changelog

Every change to what the frontend can call. **BREAKING** marks changes that need a frontend
update. Dates are release dates (merge to `main`, deployed to Render).

## v1.6 — 27 Dec 2026 (PMR sprint 3; GAP-019 to GAP-022, GAP-025)

Docs: [v1.6](v1.6/README.md). Nothing that already worked changes. The new PMR writes differ
from the PMR OpenAPI v1.0 contract in the places listed under **Differs from the PMR contract**.

### Added — PMR history tabs and patient record

| Endpoint | Permission | Notes |
|---|---|---|
| `GET /api/v1/pmr/patients/{patientRid}/vitals?from=&to=&encounterRid=` | `VITALS_READ` | Vitals tab across encounters: default last 7 days, at most 90 (422); `latest`, `series` (each point with `encounterRid`), NEWS2 (GAP-019) |
| `GET /api/v1/pmr/patients/{patientRid}/diagnoses?status=&page=&size=` | `PMR_READ` | Diagnosis history across encounters, newest first, `recordedByDisplay` (GAP-020) |
| `GET /api/v1/pmr/patients/{patientRid}/appointments?when=&from=&to=&status=&page=&size=` | `APPOINTMENT_MGMT_READ` | This patient only, filtered by the server; FHIR Appointment.status (GAP-021) |
| `GET /api/v1/pmr/patients/{patientRid}/allergies` | `ALLERGY_READ` | Status, items with `version` and `onset`, NKA / NKDA `assertion` |
| `POST /api/v1/pmr/patients/{patientRid}/allergies` | `ALLERGY_CREATE` | An allergy (SNOMED CT) **or** an NKA / NKDA statement: both or neither 422; statement next to an active allergy 409 `CONFLICT` |
| `PATCH /api/v1/pmr/allergies/{allergyRid}` | `ALLERGY_CREATE` | Clinical / verification status with `version`; entered-in-error is final (409 `INVALID_STATUS_TRANSITION`) |
| `GET /api/v1/pmr/patients/{patientRid}/medications?status=` | `MEDICATION_READ` | FHIR MedicationStatement, active first (GAP-022) |
| `POST /api/v1/pmr/patients/{patientRid}/medications` | `MEDICATION_CREATE` (new) | Record a medication (ATC / SFDA code, UCUM dose, SNOMED route) |
| `PATCH /api/v1/pmr/medications/{medicationRid}` | `MEDICATION_CREATE` | Status / end with `version`; entered-in-error is final |
| `PATCH /api/v1/pmr/patients/{patientRid}` | `PATIENT_MGMT_UPDATE` | Names, birth date, sex, mobile, `nationalityIso2` (needs `PMR_VIEW_NATIONALITY`, else 403), with the banner's `version` |
| `POST` / `DELETE /api/v1/pmr/patients/{patientRid}/identity-verification` | `PATIENT_MGMT_UPDATE` | Set / clear ID verification; `method` = HL7 v2 0203 type the patient has (GAP-003) |
| `POST /api/v1/pmr/patients/{patientRid}/flags`, `PATCH /api/v1/pmr/flags/{flagRid}` | `PATIENT_MGMT_UPDATE` | Manual alerts `V` / `I` / `F` / `D`; one active per letter; manual `N` 422; `V` keeps the VIP mark in step (GAP-004) |

### Added — PMR action bar

Each follows the banner's `availableActions` and writes through the EMR service; EMR errors come
back unchanged. Each answers 403 `FORBIDDEN` without the permission, 409 `PATIENT_DECEASED`,
409 `ENCOUNTER_CLOSED`, 422 when `patientRid` is not the encounter's patient, 404 for another
tenant.

| Endpoint | Permission | Notes |
|---|---|---|
| `POST /api/v1/pmr/encounters/{encounterRid}/orders` | `LABORATORY_CREATE` (lab) / `RADIOLOGY_CREATE` (rad) | 201 `{ rid }`; order number generated |
| `POST /api/v1/pmr/encounters/{encounterRid}/vitals` | `VITALS_CREATE` | One reading set; 201 `{ rids, point, flags, critical }` |
| `POST /api/v1/pmr/encounters/{encounterRid}/diagnoses` | `DIAGNOSIS_CREATE` | ICD-10; `primary` → PRIMARY else SECONDARY; second active PRIMARY 409 `CONFLICT` |
| `POST /api/v1/pmr/patients/{patientRid}/appointments` | `APPOINTMENT_MGMT_CREATE` | 409 `SLOT_TAKEN`; 409 `ENCOUNTER_CLOSED` when the latest encounter is closed (being confirmed with the business) |
| `POST /api/v1/pmr/encounters/{encounterRid}/transfer` | `ADT_MGMT_UPDATE` | Ward / room / bed within the encounter's branch; 409 `NOT_ADMITTED` |
| `POST /api/v1/pmr/encounters/{encounterRid}/discharge` | `ADT_MGMT_UPDATE` | HL7 0112 disposition; `expired` marks the patient deceased; 409 `NOT_ADMITTED` |

### Differs from the PMR contract (PMR OpenAPI v1.0)

- Orders: `name` is added and required (plain text until the order catalogue, GAP-015).
- Vitals write: the response is `{ rids, point, flags, critical }`, not `{ rid }`.
- Diagnoses write: `display { en, ar }` is added and required; `onsetDate` is added.
- Appointments write: `provider` must be a practitioner's user id (`GET /pmr/practitioners`),
  else 422; `durationMinutes` and `encounterRid` are added.
- Transfer: `toRoom` is added; `toBranchId` must be the encounter's branch (else 422, GAP-016).
- Discharge: disposition `other` needs `note`.
- `DELETE …/identity-verification` returns 200 with the new patient `version`, not 204.

### Changed (additive)

- `GET /pmr/patients/{patientRid}/banner`: `alerts[].rid` and `alerts[].version` (absent for a
  `V` derived from the VIP mark).
- `PUT /emr/patients/{rid}`: optional `nationalityIso2` (ISO 3166-1 alpha-2; needs
  `PMR_VIEW_NATIONALITY`, else 403).
- `POST /emr/adt/discharge`: optional `dischargeNote` (≤ 500); the response is unchanged.
- Permission added: `MEDICATION_CREATE` (DOCTOR, PHARMACIST, TENANT_ADMIN). **Users must sign
  in again** to receive it.
- Audit log: entity types `ALLERGY`, `MEDICATION`, `FLAG`; patient rows `IDENTITY_VERIFIED` /
  `IDENTITY_CLEARED`.

## v1.5 — 23 Dec 2026 (PMR sprint 2; fixes for GAP-007, GAP-013, GAP-017)

Docs: [v1.5](v1.5/README.md). One behaviour change (nationality); everything else is additive.

### Added — PMR (screens)

| Endpoint | Permission | Notes |
|---|---|---|
| `GET /api/v1/pmr/folders?branchId=` | `PMR_READ` | Folder pane: MY, one `WARD:<code>` per ward, PREADMIT, CLOSED_24H, NEW_RESULTS (`highlight` when > 0), with counts |
| `GET /api/v1/pmr/list?folder=&groupBy=&sort=&encounterState=&q=&branchId=&page=&size=` | `PMR_READ` | Grouped list rows; tags SIMILAR_NAME / DECEASED / CLOSED; per-user `unread` |
| `GET /api/v1/pmr/search?q=` | `PMR_READ` | Quick find by MRN, name (en/ar) or national id; at most 20; patients with or without an encounter |
| `GET /api/v1/pmr/patients/{patientRid}/summary?encounterRid=` | `PMR_READ` | Summary tab with `earlyWarning` (NEWS2), `readmission30d` / `edReturn72h` (+ `readmissionOf` / `edReturnOf`), `activeDiagnoses` across encounters |
| `GET /api/v1/pmr/patients/{patientRid}/visits?patientClass=&from=&page=&size=` | `PMR_READ` | Visits tab, newest first |
| `GET /api/v1/pmr/patients/{patientRid}/results?category=&abnormalOnly=&encounterRid=&page=&size=` | `LABORATORY_READ` or `RADIOLOGY_READ` | Results tab across encounters, critical and abnormal first, per-user `unread` |
| `POST /api/v1/pmr/patients/{patientRid}/results/seen` | `LABORATORY_READ` or `RADIOLOGY_READ` | 204; clears `unread`, `newAbnormal` and the board's `newResults` for the caller |
| `GET /api/v1/pmr/patients/{patientRid}/orders?status=&from=&to=&encounterRid=&page=&size=` | `LABORATORY_READ` or `RADIOLOGY_READ` | Orders tab across encounters, newest first |
| `GET /api/v1/pmr/practitioners?q=&page=&size=` | `PMR_READ` | Attending picker: active DOCTOR / NURSE users of the tenant |
| `PUT /api/v1/pmr/me/preferences` | any signed-in user | Saves UI preferences with `version` (409 `VERSION_CONFLICT` when stale); fields left out keep their value |

### Changed

- **Behaviour change:** `GET /emr/patients/{rid}`, `/mrn/{mrn}`, `PUT /{rid}`, `GET /{rid}/log`
  return `nationality: null` (and drop it from the change log) unless the caller has
  `PMR_VIEW_NATIONALITY` or is a platform admin (GAP-013).
- `GET /emr/results/critical`: optional `patientRid` (GAP-007).
- `POST /emr/results/{rid}/acknowledge`: optional body `{ "actionTaken" }` (≤ 500 characters);
  results return `acknowledgedActionTaken` (GAP-017).
- `POST /emr/encounters`, `/emr/adt/register`, `/emr/adt/admit`: optional `patientType`
  (`DC` = day case, HL7 PV1-18); responses return it. Attendings are stored as the practitioner's
  user id; encounter and ADT responses add `attendingDisplay { en, ar }`.
- PMR board and banner: `attendingDisplay`; board `attending.display` is now the attending's
  name; class `DC` for day cases.
- FHIR Encounter.class `SS` for a day case (an incoming `SS` is stored as day case).
- PMR contract (`doc/pmr/CONTRACT_CHANGES.md` in the backend repo): `Diagnosis.display` is
  `{ en, ar }`; `ListRow` encounter fields nullable (search rows without an encounter).
- Audit log: `RESULTS_SEEN` and `PMR_PREFERENCES_SAVED` events.

## v1.4 — 22 Dec 2026 (PMR sprints 0 and 1)

Docs: [v1.4](v1.4/README.md). Nothing breaking.

### Added — PMR (screens, read only)

| Endpoint | Permission | Notes |
|---|---|---|
| `GET /api/v1/pmr/context` | `PMR_READ` | Tenant, branches with plate codes, roles, permission codes, saved PMR preferences |
| `GET /api/v1/pmr/board?patientClass=&encounterState=&q=&branchId=&page=&size=` | `PMR_READ` | Plate cards (open + closed in the last 24 h), `counts.byClass` / `counts.byEncounterState`; size default 50, max 100; refreshed within ~5 s of a change |
| `GET /api/v1/pmr/patients/{patientRid}/banner?encounterRid=` | `PMR_READ` | Banner with allergies, `allergyStatus` (ALG_HIGH / ALG / NKA / NR), alerts, `deceased`, `identityVerified`, `availableActions`; records a VIEW_RECORD audit event |

### Changed (additive)

- `GET/POST/PUT /api/v1/branches`: optional `plateCode` (3 upper-case letters, unique per
  tenant; 400 if malformed, 409 if taken). Existing branches got a default.
- EMR patient responses (`GET /emr/patients/{rid}`, `/mrn/{mrn}`, `/search`, `PUT /{rid}`):
  `isDeceased`, `deceasedDatetime`. A discharge with condition EXPIRED or disposition 20 sets them.
- FHIR Patient: `deceasedDateTime`.
- Audit log: `actionType: READ`, `entityType: PATIENT` rows with `newValue.event = "VIEW_RECORD"`
  when a PMR banner is opened.

### Other changes

- Permissions added: `PMR_READ`, `PMR_VIEW_NATIONALITY`, `ALLERGY_CREATE`, `ALLERGY_READ`,
  `MEDICATION_READ`, `ENCOUNTER_LATE_ENTRY`; PHARMACIST also gets `LABORATORY_READ` and
  `RADIOLOGY_READ`. **Users must sign in again** to receive them.
- Outbound HL7 ADT^A01: MSH-7, EVN-2 and the admit time are 14 digits (were `…H24…`).
- CORS hotfix (also live for v1.3): `X-Branch-Id`, `X-Tenant-Id`, `X-Trace-Id` allowed;
  `X-Trace-Id` and `Location` exposed.
- Swagger group `pmr` (`/api-docs/pmr`); Bruno folder PMR.

## v1.3 — 13 Dec 2026 (EMR sprint 2, part B)

Core and earlier EMR endpoints unchanged. Docs: [v1.3](v1.3/README.md).

### Added — EMR (screens)

| Endpoint | Permission | Notes |
|---|---|---|
| `POST /api/v1/emr/orders` | `LABORATORY_CREATE` (LAB) or `RADIOLOGY_CREATE` (RAD) | Place an order, HL7 NW (201; 409 `ORDER_NUMBER_EXISTS`) |
| `PATCH /api/v1/emr/orders/{rid}/cancel` | `LABORATORY_DELETE` / `RADIOLOGY_DELETE` | Cancel while ORDERED; `cancelReason` required |
| `GET /api/v1/emr/orders/encounter/{rid}?page=&size=` | `LABORATORY_READ` / `RADIOLOGY_READ` | Paged, newest first, only the types you may read (the API document shows a plain array) |
| `POST /api/v1/emr/results` | `LABORATORY_UPDATE` / `RADIOLOGY_UPDATE` | Result with observations (201); moves the order to IN_PROGRESS or COMPLETED |
| `GET /api/v1/emr/results/{rid}` | `LABORATORY_READ` / `RADIOLOGY_READ` | Result with observations |
| `GET /api/v1/emr/results/critical?page=&size=` | `LABORATORY_READ` or `RADIOLOGY_READ` | Unacknowledged critical results with `patientMrn`, paged (the API document shows a plain array) |
| `POST /api/v1/emr/results/{rid}/acknowledge` | LAB: `LABORATORY_READ` + `LABORATORY_APPROVE`; RAD: `RADIOLOGY_READ` + `RADIOLOGY_UPDATE` | Acknowledge a critical result; it leaves the critical list. Not in the API document |
| `POST /api/v1/emr/appointments` | `APPOINTMENT_MGMT_CREATE` | Book, S12 (201; 409 `APPOINTMENT_ID_EXISTS`, `SLOT_TAKEN`) |
| `PUT /api/v1/emr/appointments/{rid}` | `APPOINTMENT_MGMT_UPDATE` | Change, S13; partial, `version` required; status MODIFIED |
| `PATCH /api/v1/emr/appointments/{rid}/cancel` | `APPOINTMENT_MGMT_DELETE` | Cancel, S14; `cancelReason` required |
| `GET /api/v1/emr/appointments/today?clinicCode=&providerId=&status=&page=&size=` | `APPOINTMENT_MGMT_READ` | UTC day, in start order, paged |

### Added and changed — FHIR (external systems only)

- Added read and search for `ServiceRequest`, `DiagnosticReport`, `Observation` (search needs
  `category`), `Appointment` and `Condition`; all listed in `/fhir/metadata`.
- **Changed:** `POST /fhir/Bundle` now applies transaction Bundles all or nothing (it answered
  501 before). Each entry needs the permission of its REST endpoint; a reference to an entry of
  another resource type is 422; conflicts are 409; batch and message Bundles stay 501.

### Other changes

- Error codes added (all 409): `ORDER_NUMBER_EXISTS`, `APPOINTMENT_ID_EXISTS`, `SLOT_TAKEN`.
- Permissions added: `RADIOLOGY_CREATE/READ/UPDATE/DELETE`, `LABORATORY_DELETE`. Role changes:
  DOCTOR and TENANT_ADMIN get all of them; NURSE gets `RADIOLOGY_READ`; RECEPTIONIST gets
  `APPOINTMENT_MGMT_DELETE`; LAB_TECHNICIAN gets `RADIOLOGY_CREATE/READ/UPDATE`. **Users must sign
  in again** to receive them.
- Swagger's core group now documents the `access_token` cookie instead of `bearerAuth`
  (documentation only).
- Bruno collection: new folders EMR-Orders, EMR-Results, EMR-Appointments, and FHIR searches and
  Bundle examples.

## v1.2 — 13 Dec 2026 (EMR sprint 2, part A)

Core and FHIR unchanged. Docs: [v1.2](v1.2/README.md).

### Changed

- `PATCH /api/v1/emr/encounters/{rid}/status`: `FINISHED` or `CANCELLED` for an encounter with
  an ACTIVE admission is now 409 `INVALID_STATUS_TRANSITION`. Close admitted encounters with
  discharge or cancel admission. Screens that only use it for outpatient/emergency encounters
  are not affected.

### Added — EMR (screens)

| Endpoint | Permission | Notes |
|---|---|---|
| `GET /api/v1/emr/patients/{rid}` | `PATIENT_MGMT_READ` | Full patient by rid (same body as PUT) |
| `POST /api/v1/emr/adt/admit` | `ADT_MGMT_CREATE` | Admit inpatient, A01 (201; 409 `ALREADY_ADMITTED`); can open the encounter from `patientRid` + `visitNumber` |
| `POST /api/v1/emr/adt/register` | `ADT_MGMT_CREATE` | Outpatient/emergency visit, A04 (201; 409 `CONFLICT` if already registered or pre-admitted) |
| `POST /api/v1/emr/adt/preadmit` | `ADT_MGMT_CREATE` | Pre-admission, A05 (201). Not in the API document |
| `POST /api/v1/emr/adt/transfer` | `ADT_MGMT_UPDATE` | Transfer, A02 (201; 409 `NOT_ADMITTED`) |
| `POST /api/v1/emr/adt/discharge` | `ADT_MGMT_UPDATE` | Discharge, A03; encounter FINISHED (201; 409 `NOT_ADMITTED`) |
| `PATCH /api/v1/emr/adt/admit/{rid}/cancel` | `ADT_MGMT_DELETE` | Cancel an ACTIVE admission, A11 |
| `GET /api/v1/emr/patients/{rid}/admissions?page=&size=` | `ADT_MGMT_CREATE` or `PATIENT_MGMT_READ` | Paged, newest first. Not in the API document |
| `POST /api/v1/emr/vitals` | `VITALS_CREATE` | One LOINC vital; server sets `abnormalFlag`, `isAbnormal`, `isCritical` (201) |
| `GET /api/v1/emr/vitals/encounter/{rid}?page=&size=` | `VITALS_READ` | Paged, newest first (the API document shows a plain array) |
| `POST /api/v1/emr/diagnoses` | `DIAGNOSIS_CREATE` | ICD-10 diagnosis (201; 409 `CONFLICT` for a second ACTIVE PRIMARY). Not in the API document |
| `GET /api/v1/emr/encounters/{rid}/diagnoses?page=&size=` | `DIAGNOSIS_READ` | Paged, newest first. Not in the API document |
| `PATCH /api/v1/emr/diagnoses/{rid}/status` | `DIAGNOSIS_CREATE` | ACTIVE ↔ RESOLVED, ENTERED_IN_ERROR; `version` required. Not in the API document |

### Other changes

- Error codes added (all 409): `ENCOUNTER_CLOSED`, `PATIENT_DECEASED`, `ALREADY_ADMITTED`,
  `NOT_ADMITTED`. See the [integration guide](v1.2/integration-guide.md#4-emr-error-codes-and-what-the-ui-should-do).
- ADT, vitals: event times in the future are 422 (2 minutes of clock difference allowed);
  transfer and discharge cannot be dated before the latest transfer.
- Permissions added: `ADT_MGMT_CREATE/UPDATE/DELETE`, `VITALS_CREATE/READ`,
  `DIAGNOSIS_CREATE/READ`. The system NURSE role also got `LABORATORY_READ` and
  `APPOINTMENT_MGMT_READ`. **Users must sign in again** to receive them.
- One endpoint accepts any one of several permissions (`GET /emr/patients/{rid}/admissions`).
- Bruno collection: new folders EMR-ADT, EMR-Vitals, EMR-Diagnoses and environment variable `adtMrn`.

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
