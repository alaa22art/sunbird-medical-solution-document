# Integration guide — API v1.6

> [back to the v1.6 index](README.md)

How the screens (web and mobile) talk to the Sunbird backend. This covers the rules shared by
every endpoint. Each endpoint's own details (permission, request, response, errors, examples)
are in the module files listed in [README.md](README.md). If something you need is missing,
that is a backend bug: tell the backend team.

## 1. Environments

| | Base URL | Swagger |
|---|---|---|
| Local | `http://localhost:8080/api/v1` | `http://localhost:8080/swagger-ui.html` |
| Render (shared test) | `https://sunbird-core-backend.onrender.com/api/v1` | `https://sunbird-core-backend.onrender.com/swagger-ui.html` |

- Render runs on the free plan. It sleeps after 15 minutes without traffic, and **the first
  request after that takes about a minute**. Show a loading state; do not treat that delay as an
  error. Use a request timeout of at least 90 s for the first call.
- Every merge to `main` deploys to Render. New database migrations run on startup.
- Use `localhost`, not `127.0.0.1`. The cookies are set for the host you call.
- Test logins for each role are shared privately and are not in this repo.

## 2. Authentication: cookies only

- `POST /auth/login` with `{ "username", "password" }` sets two HttpOnly cookies:
  `access_token` (path `/`, 15 min) and `refresh_token` (path `/api/v1/auth`, 7 days). The
  JSON body holds the profile (`username`, `role`, `tenantId`, `permissions`, ...) and **no tokens**.
- Send every request with credentials (`fetch(..., { credentials: 'include' })`,
  axios `withCredentials: true`). Never set an `Authorization` header. There is no Bearer
  auth for any module, the EMR and the mobile app included.
- **On 401:** call `POST /auth/refresh` once (no body; the cookie is sent automatically). It
  rotates both cookies. Then retry the original request once. If refresh fails, go to login.
  Queue parallel requests behind a single refresh.
- `POST /auth/logout` clears the cookies (204).
- **Permissions are inside the access token.** After an admin changes a role, or after a
  release that adds permission codes (EMR sprint 1 did), the user must sign in again or wait
  for the next refresh to see them.

## 3. Response formats: Core vs EMR

Core (admin) endpoints and EMR endpoints use **different formats**. The path tells you which
one you get.

| Paths | Success body | Error body |
|---|---|---|
| `/api/v1/...` (Core: auth, users, tenants, roles, ...) | the object or array itself | `{ timestamp, status, error, message }`; validation 400: `error: "Validation Failed"`, `errors: { field: message }` |
| `/api/v1/emr/...`, `/api/v1/pmr/...` | `{ success: true, code, message, data, timestamp, traceId }` | `{ success: false, code, message, errorCode, errors: [{ field, message }], traceId }` |
| `/api/v1/fhir/...` (external systems only) | FHIR resource, `application/fhir+json` | FHIR `OperationOutcome` |

Screens never call `/fhir`. That API is for NPHIES, labs and other hospital systems.

One axios interceptor that unwraps EMR responses and normalises errors from both formats:

```ts
api.interceptors.response.use(
  (res) => {
    const body = res.data;
    // EMR envelope -> return only data; Core -> unchanged
    return body && typeof body === 'object' && 'success' in body && 'data' in body
      ? { ...res, data: body.data, envelope: body }
      : res;
  },
  async (error) => {
    const { response, config } = error;
    if (response?.status === 401 && !config._retried && !config.url.includes('/auth/')) {
      config._retried = true;
      await refreshOnce();               // POST /auth/refresh, shared promise
      return api(config);
    }
    const b = response?.data ?? {};
    // Normalised: { status, code, message, fieldErrors: { field: message }, traceId }
    const fieldErrors = Array.isArray(b.errors)
      ? Object.fromEntries(b.errors.map((e) => [e.field, e.message]))  // EMR
      : (b.errors ?? {});                                               // Core
    return Promise.reject({
      status: response?.status,
      code: b.errorCode ?? b.error,      // EMR errorCode, Core error text
      message: b.message,
      fieldErrors,
      traceId: b.traceId ?? response?.headers?.['x-trace-id'],
    });
  },
);
```

**Trace id.** Every EMR and FHIR response has an `X-Trace-Id` header, and EMR bodies also carry
`traceId`. Show it in error toasts ("Reference: ...") so support can find the log line. You
may send your own `X-Trace-Id` (letters, digits, `.`, `_`, `-`, at most 64 characters) to
correlate requests.

## 4. EMR error codes and what the UI should do

| HTTP | `errorCode` | When | UI action |
|---|---|---|---|
| 400 | `BAD_REQUEST` | malformed JSON, wrong type in a path or query parameter, missing parameter | Client bug: fix the request |
| 401 | `UNAUTHORIZED` | no or expired cookie | Refresh once and retry, else go to login |
| 403 | `FORBIDDEN` | missing permission, or a tenant you may not use | Hide or disable the action; show "no permission" |
| 403 | `NOT_IN_BRANCH` | `X-Branch-Id` is not a branch of your tenant | Ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | no such record, **or it belongs to another tenant** | Show "not found" |
| 405 | `METHOD_NOT_ALLOWED` | wrong HTTP method | Client bug |
| 409 | `MRN_EXISTS` | MRN already used in this tenant | Show under the MRN field (`errors[0].field = "mrn"`) |
| 409 | `VISIT_NUMBER_EXISTS` | visit number already used in this tenant | Show under the visit number field |
| 409 | `VERSION_CONFLICT` | someone saved the record after you loaded it | Reload, re-apply the edit, resubmit with the new `version` |
| 409 | `INVALID_STATUS_TRANSITION` | for example FINISHED → ARRIVED; finishing/cancelling an encounter that has an active admission through the encounter status endpoint; cancelling an order that already has a result; a result for a cancelled order; acknowledging a result that is not critical or was already acknowledged; changing a cancelled or completed appointment | Reload; offer only the allowed next actions (state tables in sections 11 and 12) |
| 409 | `ENCOUNTER_CLOSED` | write to an encounter that is FINISHED or CANCELLED (vitals, diagnoses, ADT) | Reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | clinical write for a patient discharged as deceased (condition EXPIRED or disposition 20) | Show the patient as deceased; block clinical entry |
| 409 | `ALREADY_ADMITTED` | admit a patient who already has an ACTIVE admission, or register an admitted encounter as outpatient/emergency | Open the active admission (on admit, `errors[0]` is `{ "field": "admitRid", "message": "<rid>" }`) |
| 409 | `NOT_ADMITTED` | transfer or discharge an encounter without an ACTIVE admission | Reload; admit first |
| 409 | `ORDER_NUMBER_EXISTS` | `placerOrderNumber` already used in this tenant | Show under the order number field |
| 409 | `APPOINTMENT_ID_EXISTS` | `placerAppointmentId` already used in this tenant | Show under the appointment id field |
| 409 | `SLOT_TAKEN` | the provider already has an appointment overlapping that time (`errors[0]` is `{ "field": "startDatetime", "message": "...APT-...from...to..." }`) | Show the clash; offer another time |
| 409 | `CONFLICT` | a second ACTIVE PRIMARY diagnosis, a second pending pre-admission, registering an encounter twice or one with a pending pre-admission, or another uniqueness conflict | Show the message |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | body is not JSON | Client bug: send `Content-Type: application/json` |
| 422 | `VALIDATION_FAILED` | field validation | Show each `errors[].message` under `errors[].field` (nested fields look like `contact.email`, `identifiers[0].idType`) |
| 500 | `INTERNAL_ERROR` | server bug | Generic error with the trace id |

Each endpoint's module file (and Swagger) lists the exact codes it can return.

**Unknown fields are ignored** (Core and EMR). Sending extra keys (for example `tenantId` or `userId`) is never
an error.

## 5. Tenant and branch

- **Tenant** comes from the signed-in user's cookie. Never send it in a body; it is ignored.
  Every EMR read and write is limited to that tenant, and another tenant's record answers 404.
- A **platform admin** (SUPER_ADMIN, ADMIN) has no tenant. They must send
  `X-Tenant-Id: <tenant uuid>` on EMR calls, or the call answers 403 `FORBIDDEN`. A tenant user
  may send it only for a tenant they have been given access to.
- **Branch:** send `X-Branch-Id: <branch uuid>` with the branch the user picked. It must be a
  branch of the tenant, or the call answers 403 `NOT_IN_BRANCH`.
  - Creating an encounter needs a branch: the header, or `branchId` in the body (the header wins).
    The same applies to admit / register / pre-admit when they open the encounter.
  - The dashboard uses the header, then `branchId`, then the tenant's headquarters branch.
- **Plate code:** every branch has `plateCode`, three upper-case letters unique in the tenant
  (`GET /branches` returns it; the PMR board shows it). Existing branches got a default from
  their `branchCode`, which an admin can change with `PUT /branches/{id}`. `POST` without it
  derives one; a value that is not `^[A-Z]{3}$` is 400 `errors.plateCode`, a taken one is 409.

## 6. Paging and search

EMR lists use the same paged shape as Core:

```json
{ "content": [ ... ], "page": 0, "size": 20, "totalElements": 57, "totalPages": 3, "last": false }
```

- `page` is 0-based. `size` defaults to 20 and must be 1–100 (otherwise 422).
- In EMR responses this object sits inside `data`.
- `GET /emr/patients/search?q=` matches MRN, national id and names (English or Arabic), and
  returns the newest first. Encounters and admissions of a patient, and vitals and diagnoses of
  an encounter, also come newest first.

### Core lists

- Core lists accept `page` (0-based), `size` (default 20), and on most lists `search` and
  `sort=field:asc|desc`. Send the direction: a known field without `:asc` sorts descending.
  Each list's allowed sort fields are in its module file.
- **Two shapes:** `GET /tenants`, `/branches`, `/roles` and `/modules` return a plain array when
  you send none of their paging/filter parameters, and the paged object otherwise. Each module
  file lists the exact keys. The other Core lists are always paged.
- Core `DELETE` answers `204` with no body (except `DELETE /users/{id}/sessions/all`: `200`
  `{ "terminated": n }`). Deletes are soft: the record disappears from lists.

## 7. Dates and times

- Times are ISO-8601 in UTC with `Z`, for example `2026-01-15T09:32:00Z`. Core times carry
  milliseconds (`2026-10-21T07:15:30.123Z`); parse both with a standard ISO parser. Send them the same way;
  an offset such as `+03:00` is accepted and converted to UTC.
- Dates without a time (`dateOfBirth`, `summaryDate`, `expiryDate`) are `yyyy-MM-dd`.
- Convert to the user's time zone only for display. The dashboard's "today" is the UTC day.
- Event times you leave out (`admitDatetime`, `registerDatetime`, `transferDatetime`,
  `dischargeDatetime`, `recordedDatetime`, ...) default to now. Event times you send cannot be in
  the future (422; up to 2 minutes ahead is accepted for clock differences). `lengthOfStayDays` defaults to
  the number of UTC calendar days between admission and discharge.

## 8. Bilingual fields `{ en, ar }`

Records with names in two languages have the separate fields plus a ready-made `name`
object:

```json
"firstName": "Ahmed", "lastName": "Al-Rashidi",
"firstNameAr": "أحمد", "lastNameAr": "الرشيدي",
"fullName": "Ahmed Al-Rashidi",
"name": { "en": "Ahmed Al-Rashidi", "ar": "أحمد الرشيدي" }
```

Show `name[locale]`, falling back to `name.en` when the Arabic one is `null`. Send the separate
fields when you create or update a record.

## 9. Optimistic locking (`version`)

Every EMR record has a `version`. To change it:

1. Keep the `version` you got when you loaded the record.
2. Send it back in the body:
   - `PUT /emr/patients/{rid}`: **required** (422 without it).
   - `PATCH /emr/encounters/{rid}/status`: optional, because the API document's body has none.
     **Always send it from the screens**: without it, the change is not checked against a
     concurrent edit (only the transition rules apply).
   - `PATCH /emr/adt/admit/{rid}/cancel`: optional (the API document's body has none); always
     send the admission's `version`.
   - `PATCH /emr/diagnoses/{rid}/status`: **required**.
3. The response has the new `version`. Use it for the next edit.
4. **409 `VERSION_CONFLICT`** means someone else saved first. Reload, show the user the
   current data, and let them re-apply their change.

`If-Match`/ETag headers and `Idempotency-Key` are **not used yet**. The version in the body is the
only concurrency control for now. This guide will say so when that changes.

## 10. Permissions

- Each endpoint needs one permission code (Swagger shows it under "Permission", and as
  `x-permissions`). A few accept **any one of** several codes; Swagger says "any of" and lists
  them as `x-permissions-any` (`GET /emr/patients/{rid}/admissions`: `ADT_MGMT_CREATE` or
  `PATIENT_MGMT_READ`; and the order/result endpoints, where the record's type decides: see
  section 12). Use the `permissions` array from login to show or hide actions.
  PMR banners also return `availableActions` per patient and encounter (section 13); use it
  there instead of computing the rules yourself.
- SUPER_ADMIN and ADMIN pass every check. TENANT_ADMIN does not; it has the codes it was given.
- EMR sprint 1 codes (system roles):

| Code | NURSE | DOCTOR | RECEPTIONIST | TENANT_ADMIN |
|---|---|---|---|---|
| `PATIENT_MGMT_READ` | ✓ (new) | ✓ | ✓ | ✓ |
| `PATIENT_MGMT_CREATE` / `_UPDATE` | | ✓ | ✓ | ✓ |
| `ENCOUNTER_MGMT_READ` | ✓ | ✓ | ✓ | ✓ |
| `ENCOUNTER_MGMT_CREATE` | ✓ | ✓ | ✓ | ✓ |
| `ENCOUNTER_MGMT_UPDATE` | ✓ | ✓ | | ✓ |
| `EMR_DASHBOARD_READ` | ✓ | ✓ | ✓ | ✓ |
| `EMR_DASHBOARD_REFRESH` | | | | ✓ |

(The PATIENT_MGMT rows for DOCTOR, RECEPTIONIST and TENANT_ADMIN were already in place.)

- EMR sprint 2 part A codes (system roles; V009):

| Code | NURSE | DOCTOR | RECEPTIONIST | TENANT_ADMIN |
|---|---|---|---|---|
| `ADT_MGMT_CREATE` (admit, register, pre-admit) | ✓ | ✓ | ✓ | ✓ |
| `ADT_MGMT_UPDATE` (transfer, discharge) | ✓ | ✓ | | ✓ |
| `ADT_MGMT_DELETE` (cancel admission) | | ✓ | | ✓ |
| `VITALS_CREATE` / `VITALS_READ` | ✓ | ✓ | | ✓ |
| `DIAGNOSIS_CREATE` (add, change status) | | ✓ | | ✓ |
| `DIAGNOSIS_READ` | ✓ | ✓ | | ✓ |

  NURSE also gets the existing `LABORATORY_READ` and `APPOINTMENT_MGMT_READ` (used by the part B
  screens). Users must sign in again to receive new codes.

- EMR sprint 2 part B codes (system roles; ✓* = new in V011, ✓** = new in V013, the rest existed):

| Code | NURSE | DOCTOR | RECEPTIONIST | LAB_TECHNICIAN | TENANT_ADMIN |
|---|---|---|---|---|---|
| `LABORATORY_CREATE` (LAB order) | | ✓ | | ✓ | ✓ |
| `LABORATORY_READ` (LAB orders/results, critical list) | ✓ | ✓ | | ✓ | ✓ |
| `LABORATORY_UPDATE` (LAB result) | | ✓ | | ✓ | ✓ |
| `LABORATORY_APPROVE` (acknowledge a critical LAB result) | | ✓ | | ✓ | ✓ |
| `LABORATORY_DELETE` (cancel a LAB order) | | ✓* | | | ✓* |
| `RADIOLOGY_CREATE` (RAD order) | | ✓* | | ✓** | ✓* |
| `RADIOLOGY_READ` | ✓* | ✓* | | ✓** | ✓* |
| `RADIOLOGY_UPDATE` (RAD result; also acknowledges a critical RAD result) | | ✓* | | ✓** | ✓* |
| `RADIOLOGY_DELETE` (cancel a RAD order) | | ✓* | | | ✓* |
| `APPOINTMENT_MGMT_CREATE` / `_UPDATE` (book, change) | | ✓ | ✓ | | ✓ |
| `APPOINTMENT_MGMT_DELETE` (cancel) | | ✓ | ✓** | | ✓ |
| `APPOINTMENT_MGMT_READ` | ✓ | ✓ | ✓ | | ✓ |

  LAB_TECHNICIAN has the same access to radiology as to laboratory: no DELETE, so cancelling an
  order stays with DOCTOR and TENANT_ADMIN.

## 11. ADT, vitals and diagnoses: rules the screens rely on

**Every clinical write** (ADT, vitals, diagnoses) checks, in this order: the encounter is in your
tenant (404), `patientRid` if sent is the encounter's patient (422), the patient is not deceased
(409 `PATIENT_DECEASED`), the encounter is not FINISHED or CANCELLED (409 `ENCOUNTER_CLOSED`).
Reads stay allowed for closed encounters and deceased patients.

**Opening the visit.** Admit, register and pre-admit take `encounterRid` for an existing
encounter, or `patientRid` + `visitNumber` to create the encounter in the same call (branch from
`X-Branch-Id`, as for `POST /emr/encounters`).

**ADT states**

| Event | Needs | Encounter after | ADT record after |
|---|---|---|---|
| Admit (A01) | no ACTIVE admission for the patient, else 409 `ALREADY_ADMITTED` | class `I`, IN_PROGRESS, admission time set | admission ACTIVE; a PENDING pre-admission of the encounter becomes ADMITTED |
| Register (A04) | `patientClass` O or E; no ACTIVE admission on the encounter (409 `ALREADY_ADMITTED`); not already registered and no PENDING pre-admission (409 `CONFLICT`: admit it, or open a new visit) | class O/E; PLANNED becomes ARRIVED | registration ACTIVE |
| Pre-admit (A05) | encounter PLANNED (else 409 `INVALID_STATUS_TRANSITION`); no other PENDING pre-admission (409 `CONFLICT`) | class `P`, still PLANNED | pre-admission PENDING |
| Transfer (A02) | ACTIVE admission on the encounter, else 409 `NOT_ADMITTED`; time not before the admission or the latest transfer (422) | unchanged | admission moves to the new location (new ward clears room and bed unless sent; new room clears bed) |
| Discharge (A03) | ACTIVE admission, else 409 `NOT_ADMITTED`; time not before the admission or the latest transfer (422) | FINISHED, discharge time set | admission DISCHARGED |
| Cancel admission (A11) | admission ACTIVE, else 409 `INVALID_STATUS_TRANSITION`; `cancelReason` | CANCELLED (also from IN_PROGRESS) | admission CANCELLED |

An admitted encounter is closed only through ADT: `PATCH /emr/encounters/{rid}/status` to
FINISHED or CANCELLED answers 409 `INVALID_STATUS_TRANSITION` while the encounter has an ACTIVE
admission. Show Discharge / Cancel admission instead of the status buttons for admitted encounters.

Discharging with `dischargeCondition: "EXPIRED"` (or disposition `20`) records the patient as
deceased: after that every clinical write for the patient is 409 `PATIENT_DECEASED`. Patient
responses (`GET /emr/patients/{rid}`, `/mrn/{mrn}`, search, `PUT`) carry `isDeceased` (boolean) and
`deceasedDatetime` (ISO-8601 UTC, `null` while alive): use them to show the patient as deceased
and hide clinical-entry buttons before the user tries a write.

The ward/room/bed shown for an admission is its current location (`GET
/emr/patients/{rid}/admissions`). Admit and discharge queue patient notifications (SMS
templates); sending them is sprint 3.

**Vitals flags.** `abnormalFlag` follows HL7 table 0078: `N` normal, `L`/`H` abnormal, `LL`/`HH`
critical, `A`/`AA` abnormal/critical without direction. When a built-in adult range applies, the
server sets the flag and `referenceRange` (whatever the screen sent); otherwise it keeps the
flag the screen sent. `isAbnormal` = flag present and not `N` (show amber); `isCritical` = `LL`,
`HH` or `AA` (show red). `observationName` and `unit` default from the LOINC code.

| LOINC | Vital | Unit | Normal | Critical below / above |
|---|---|---|---|---|
| 8867-4 | Heart rate | /min (also bpm) | 60–100 | 40 / 130 |
| 9279-1 | Respiratory rate | /min | 12–20 | 8 / 30 |
| 59408-5, 2708-6 | Oxygen saturation | % | 95–100 | 88 / – |
| 8310-5 | Body temperature | Cel | 36.0–37.5 | 35.0 / 40.0 |
| 8480-6 | Systolic blood pressure | mm[Hg] | 90–139 | 70 / 180 |
| 8462-4 | Diastolic blood pressure | mm[Hg] | 60–89 | 40 / 120 |
| 2339-0 | Glucose | mg/dL | 70–140 | 50 / 400 |
| 2339-0 | Glucose | mmol/L | 3.9–7.8 | 2.8 / 22.2 |
| 29463-7, 8302-2, 39156-5 | Weight, height, BMI | kg, cm, kg/m2 | no flag | – |

**Diagnoses.** ICD-10(-AM) codes (stored upper-case), `description: { en, ar }`. Types
PRIMARY, SECONDARY, ADMITTING, WORKING, DISCHARGE; one ACTIVE PRIMARY per encounter. Status ACTIVE
↔ RESOLVED; ENTERED_IN_ERROR is final (hide it or show it struck through).

## 12. Orders, results and appointments: rules the screens rely on

**Type decides the permission.** An order or result is `LAB` or `RAD`. Writing needs the
matching code (`LABORATORY_*` or `RADIOLOGY_*`, see section 10), else 403. Lists
(`GET /emr/orders/encounter/{rid}`, `GET /emr/results/critical`) only contain the types the user
may read, so a nurse without `RADIOLOGY_READ` simply sees no RAD rows. Orders and results use the
same clinical checks as section 11 (tenant, deceased patient, closed encounter).

**Order states**

| Event | Needs | Order after |
|---|---|---|
| Place (`POST /emr/orders`, HL7 NW) | open encounter; `placerOrderNumber` unique in the tenant (409 `ORDER_NUMBER_EXISTS`) | ORDERED |
| Preliminary result (`resultStatus` P) | | IN_PROGRESS |
| Final or corrected result (F, C) | | COMPLETED |
| Cancel (`PATCH /emr/orders/{rid}/cancel`, CA) | ORDERED only (else 409 `INVALID_STATUS_TRANSITION`); `cancelReason` | CANCELLED |

**Results.** `POST /emr/results` takes the header and at least one observation (`obxSequence`
unique). `orderRid` is optional; if sent, the order must be of the same encounter and type and
not cancelled, and `serviceCode`/`serviceName` default to the order's. Observation
`abnormalFlag` uses the same HL7 table as vitals: `isAbnormal` = not `N`, `isCritical` = `LL`,
`HH` or `AA`. A result with a critical observation has `hasCritical: true`.

**Critical results flow**

1. Poll `GET /emr/results/critical` every 60 seconds (API document) on screens that show alerts.
   It returns critical results nobody has acknowledged, newest first, with `patientMrn` and
   the observations (highlight those with `isCritical`). **On a patient screen send
   `patientRid`** (`GET /emr/results/critical?patientRid=1001`): the server returns only that
   patient's results. Never download the tenant-wide list to filter it in the browser.
2. A clinician opens the result and presses Acknowledge: `POST /emr/results/{rid}/acknowledge`
   with an optional body `{ "actionTaken": "..." }` (at most 500 characters; what the clinician
   did, for JCI traceability; ask for it in the dialog). A LAB result needs `LABORATORY_READ` +
   `LABORATORY_APPROVE`, a RAD result `RADIOLOGY_READ` + `RADIOLOGY_UPDATE`; without them it is
   403. The response has `acknowledgedAt`, `acknowledgedBy` and `acknowledgedActionTaken`.
3. The result leaves the critical list. Acknowledging twice, or a result without a critical
   value, is 409 `INVALID_STATUS_TRANSITION`. Acknowledging is allowed after discharge.

A final result queues the "result ready" notification; sending is sprint 3.

**Appointment states**

| Event | Needs | Appointment after |
|---|---|---|
| Book (`POST /emr/appointments`, S12) | living patient; start not in the past; `placerAppointmentId` unique in the tenant (409 `APPOINTMENT_ID_EXISTS`); provider free (409 `SLOT_TAKEN`) | SCHEDULED |
| Change (`PUT /emr/appointments/{rid}`, S13) | SCHEDULED or MODIFIED; `version`; new time not in the past and provider free | MODIFIED |
| Cancel (`PATCH /emr/appointments/{rid}/cancel`, S14) | SCHEDULED or MODIFIED; `cancelReason` | CANCELLED (frees the slot) |

NOSHOW and COMPLETED come in a later sprint. `durationMinutes` defaults to 30 and `endDatetime`
= start + duration. A provider's slots are `[start, end)`: 10:00–10:30 and 10:30–11:00 do not
clash. Appointments without `providerId` are never checked for clashes.

**"Today" is the UTC day.** `GET /emr/appointments/today` returns appointments starting between
00:00 and 24:00 UTC, as for the dashboard, in start order (a schedule, not newest first). In
Saudi Arabia (UTC+3) that is 03:00 to 03:00 local time. Filters: `clinicCode`, `providerId`,
`status`.

**External systems (FHIR).** The screens never call `/fhir`. For integrators:
`ServiceRequest`, `DiagnosticReport`, `Observation` (`lab-<rid>` result rows, `vital-<rid>`
vitals; search needs `category`), `Appointment` and `Condition` (`condition-<rid>`) can be read
and searched; `POST /fhir/Bundle` applies a transaction Bundle all or nothing (ADT through
`PUT Encounter/{id}`, a DiagnosticReport with its Observations as `result[]`, vitals,
orders, diagnoses, appointments), with `entrySource: "FHIR"`. A failing entry rolls the whole
Bundle back and the OperationOutcome names it (`issue.expression: ["Bundle.entry[2]"]`).
Swagger group `fhir` has the details; the Bruno folder FHIR has an example Bundle.

## 13. PMR (Patient Medical Record): rules the screens rely on

Read endpoints so far: `GET /api/v1/pmr/context`, `/board`, `/folders`, `/list`, `/search`,
`/practitioners`, and per patient `/banner`, `/summary`, `/visits`, `/diagnoses` (all
`PMR_READ`), `/results`, `/orders` and `POST .../results/seen` (`LABORATORY_READ` or
`RADIOLOGY_READ`), `/vitals` (`VITALS_READ`), `/appointments` (`APPOINTMENT_MGMT_READ`),
`/allergies` (`ALLERGY_READ`), `/medications` (`MEDICATION_READ`). Writes: allergies
(`ALLERGY_CREATE`), medications (`MEDICATION_CREATE`), patient details, identity verification and
alerts (`PATIENT_MGMT_UPDATE`), the action-bar actions (below), and
`PUT /api/v1/pmr/me/preferences` (any signed-in user). Same
envelope, errors, cookies, `X-Tenant-Id` and `X-Branch-Id` as EMR; Swagger group `pmr`; Bruno
folder PMR.

- **Ids are EMR rids.** `patientRid` and `encounterRid` are the numbers the EMR screens use
  (the first PMR draft had UUIDs). Tenant, branch and user ids stay UUIDs.
- **Load `/pmr/context` once after login**: tenant, branches with plate codes, the user's roles
  and permission codes, and saved PMR UI preferences (`{}` when none; `version` when saved).
- **Board** (`/pmr/board`): one card per open encounter plus encounters closed in the last
  24 hours. Filters `patientClass` (IP, OP, ED, DC, PA), `encounterState` (`ACTIVE` = open +
  recently closed, the default; `OPEN`; `CLOSED`), `q` (MRN, visit number, national id, English
  or Arabic name; `%` and `_` are plain characters), `branchId` (or the `X-Branch-Id` header;
  neither = all the tenant's branches). `size` 1–100, default 50.
  - `counts.byClass` ignores the class filter and `counts.byEncounterState` ignores the state
    filter, so each tab shows its own number whatever is selected.
  - The board is a materialized view refreshed after changes, at most once every 5 seconds: a
    new admission can take up to ~5 s to appear. Poll every 15–30 s; do not poll faster.
    The banner always reads live data.
  - Display strings are ready to show: `mrnDisplay` (digits grouped by 4), `ageDisplay`
    (`54y`, `11m`, `9d`), `name` (`Given FAMILY`), `location.display`, `stay`.
  - `stay.label` / `stay.value`: `day` + day number for inpatients (admission day = 1);
    `time` + `h:mm` since arrival for others (`Nd` after 24 h); `out` + time since discharge
    for closed encounters; `died` + time since death for deceased patients.
  - `newResults`: results newer than the last time this user looked, of the types the user may
    read (LAB with `LABORATORY_READ`, RAD with `RADIOLOGY_READ`); 0 otherwise.
  - Patient class: `DC` when the encounter is a day case (HL7 PV1-18 patient type `DC`), else
    HL7 `I` → IP, `E` → ED, `P` → PA, other → OP.
- **Allergy status** (`allergyStatus`, board and banner), from FHIR AllergyIntolerance:

| Value | Meaning | UI |
|---|---|---|
| `ALG_HIGH` | at least one active allergy with criticality high | red allergy chip |
| `ALG` | active allergies, none high | amber allergy chip |
| `NKA` | no active allergy, and a clinician recorded "no known allergies" (SNOMED 716186003 / NKDA 409137002) | "NKA" |
| `NR` | nothing recorded | "Not recorded": **never show NR as NKA** |

- **Nationality** is returned only to users with `PMR_VIEW_NATIONALITY` (RECEPTIONIST,
  TENANT_ADMIN) and platform admins: PMR board `nationality`, banner
  `classChip.nationalityIso2`, and EMR patient `nationality` (also left out of the patient
  change log). For others it is `null`. Hide the field; do not show "unknown". Writing it
  (create/update patient) needs the same permission for `nationalityIso2` (403 otherwise):
  hide the field in the edit form too.
- **Alerts / flags**: codes `D` (do not resuscitate), `I` (isolation), `F` (fall risk), `V`
  (VIP), `N` (name alert), in that order. They are FHIR Flags; the letters are only how the UI
  shows them. Banner alerts carry `label { en, ar }`, the HL7 flag `category` and the SNOMED
  `concept` when there is one.
- **`availableActions`** (banner) is the list of buttons to enable for this patient and
  encounter: the user's permissions ∩ the encounter state ∩ deceased. Values: `NEW_ORDER`,
  `RECORD_VITALS`, `TRANSFER`, `DISCHARGE`, `UPDATE_DETAILS`, `BOOK_APPOINTMENT`,
  `ADD_DIAGNOSIS`, `RECORD_ALLERGY`, `LATE_ENTRY`.
  - Closed encounter → only `LATE_ENTRY` (with `ENCOUNTER_LATE_ENTRY`).
  - `TRANSFER` / `DISCHARGE` only while the patient has an active admission.
  - Deceased patient → no orders, vitals, appointments, diagnoses, transfer or discharge (the
    EMR would answer 409 `PATIENT_DECEASED`); `UPDATE_DETAILS` and `RECORD_ALLERGY` remain.
  - Hide or disable every other button. The server still checks each write.
- **Banner encounter**: `?encounterRid=` picks one; without it the latest open encounter, else
  the latest one. A patient of another tenant, or an encounter of another patient → 404
  `NOT_FOUND`. A patient with no encounter → 404.
- **Day case**: send `"patientType": "DC"` on `POST /emr/encounters`, `/emr/adt/register` or
  `/emr/adt/admit` (any other value → 422). Encounter responses return `patientType`; the board,
  banner, visits and summary show class `DC`. Leave it out for every other encounter.
- **Attending**: pick it from `GET /pmr/practitioners?q=` (active DOCTOR / NURSE
  users of the tenant; `display { en, ar }`) and send its `userId` as `attendingProvider` /
  `attendingProviderId`. Every response with an attending adds `attendingDisplay { en, ar }`:
  the user's names, or the stored text itself for older values (`DR001`, HL7). Show
  `attendingDisplay`, never the raw id. Orders show `orderedByDisplay` the same way.
- **Results and orders by permission**: lab lines/orders need `LABORATORY_READ`, radiology
  `RADIOLOGY_READ`. With one of the two the endpoints answer with that type only and say nothing
  about the other; with neither → 403. On the summary, `safety` and `ordersResults` are left
  out without either code, and `pendingLab` / `pendingRad` without the matching one.
- **Result flags** (`flag`, HL7 table 0078): `N` normal, `H` / `L` abnormal, `HH` / `LL` / `AA`
  critical, `A` abnormal (non-numeric); no `flag` = not flagged. The Results tab sorts critical
  first, then abnormal, then newest. `acknowledged`: the critical value was acknowledged
  (`POST /results/{resultRid}/acknowledge`). `status`: preliminary / final / corrected.
- **Unread / seen**: `unread` (Results), `newAbnormal` (Summary) and `newResults` (board) are per
  user: results newer than the user's last `POST /pmr/patients/{patientRid}/results/seen` (204).
  Call it when the Results tab is opened (or on "Mark all reviewed"); later results are unread
  again. Other users are not affected.
- **Summary** (`/summary?encounterRid=`):
  - `currentEncounter`: the encounter asked for, else the latest open one, else the latest
    (cancelled encounters never show). `losDays` = calendar days since the start;
    `diagnosis` = the active primary diagnosis, else the first recorded.
  - `visitHistory`: encounters started in the last 12 months, `byClass` (all five classes,
    0 included), `lastVisit` (the encounter before the current one). `readmission30d`: the
    current encounter is an inpatient stay that started at most 30 days after a previous
    inpatient discharge of the patient (any branch; `readmissionOf` = that encounter).
    `edReturn72h`: the current encounter is an ED visit that started at most 72 hours after a
    previous ED visit ended without admission (`edReturnOf`). The …Of fields are left out when
    the flag is false.
  - `safety.criticalUnacknowledged`: this patient's critical observations not acknowledged.
  - `ordersResults.latest`: the 5 newest result lines; `pendingLab` / `pendingRad`: orders
    ordered or in progress.
  - `latestVitals`: latest value of each vital of the current encounter.
  - `earlyWarning` (NEWS2, RCP 2017, SpO2 scale 1) from the latest reading of each parameter of
    the current encounter in the last 24 hours:

| State | Fields | UI |
|---|---|---|
| complete | `score` 0–20, `band` `low` / `low-medium` / `medium` / `high`, `insufficientData: []` | score chip in the band's colour; `low-medium` = a single parameter scored 3 |
| missing data | `score: null`, `band: null`, `insufficientData`: LOINC codes without a reading (9279-1 RR, 59408-5 SpO2, 8480-6 systolic BP, 8867-4 pulse, 8310-5 temperature) | "NEWS2: not enough data" and the missing vitals; never compute a score in the UI |

  NEWS2 `parameters` lists the points of each reading used, with its time (`calculatedAt` =
  the newest). Supplemental oxygen (3151-8 / 3150-0) and consciousness (80288-4) count only
  when recorded.
  - `activeDiagnoses`: every active diagnosis of the patient across encounters, newest first,
    each with its `encounterRid`; entered-in-error diagnoses never appear.
- **Visits / Results / Orders tabs**: paged (`size` 1–100, default 50), newest first, across
  all encounters and branches of the tenant. Visits: `patientClass`, `from`; Results:
  `category` (lab | rad), `abnormalOnly`, `encounterRid`; Orders: `status` (ordered |
  in-progress | completed | cancelled), `from`, `to` (dates, UTC, inclusive), `encounterRid`.
  Diagnosis `display` is `{ en, ar }`; order `code` is for integration only (show `display`).
- **List view** (`/folders` + `/list`, blueprint §4): poll both every 60 s.
  - `/folders?branchId=` returns, in this order: `MY` (encounters whose attending is you, i.e.
    your user id was picked from `/practitioners`), one `WARD:<code>` per ward or clinic that has
    patients (label = the code until wards have names), `PREADMIT`, `CLOSED_24H`, `NEW_RESULTS`.
    The four fixed folders are always there, even at 0. Only `NEW_RESULTS` carries `highlight`
    (show the badge when `true`). Counts use `encounterState=ACTIVE`, the list's default.
  - `/list?folder=` (required; the folder `key`) with `groupBy` `ward` (default) | `class` |
    `attending` | `none`, `sort` `location` (default) | `name` | `los` (longest stay first) |
    `admitTime` (newest first), plus `encounterState`, `q`, `branchId`, `page`, `size` as on the
    board. Paging counts **rows**; `content` holds this page's rows in their groups, and a group's
    `count` is its size over every page, so a group can continue on the next page (merge it by
    `key`). Rows without a ward (or attending) are in group `NONE` (last); `groupBy=none` gives
    one group `ALL`. Group labels are ready to show (`{ en, ar }`).
  - Row `tags`: `SIMILAR_NAME` (flag N), `DECEASED`, `CLOSED`, each with a label. `unread` is the
    blue dot: results of the types you may read that you have not marked seen.
- **Quick find** (`/search?q=`, at least 3 characters, else 422): MRN, English or Arabic name
  (contains) or national id (exact), across the tenant, at most 20 rows: exact MRN first, then
  patients on the board, then by name. Same row shape as the list. A patient with no encounter
  open or closed in the last 24 hours has `encounterRid`, `patientClass`, `encounterState` null
  and no `location` / `stay`: open the banner with `patientRid` only. With `X-Branch-Id`, only
  that branch's encounter is shown.
- **Preferences** (`PUT /me/preferences`): send only what changed (e.g. `{ "density": "table",
  "version": 3 }`); fields left out keep their value. Send the `version` from `/context`
  (or the last save) and leave it out on the very first save. A stale or missing version is
  409 `VERSION_CONFLICT` (saved from another tab or device): reload `/context`, re-apply, retry.
  The response holds every saved field and the new `version`. Allowed values are the contract
  enums; anything else is 422.
- **Every PMR write** sends the `version` it read (409 `VERSION_CONFLICT` when stale: reload and
  retry), answers `{ rid, version }` (201 `{ rid }` for a new record), is recorded with entry
  source MANUAL, in the record's change log and in the audit log. The banner shows the change at
  once; the board within ~5 s. Another tenant's record is 404.
- **Vitals tab** (`/vitals?from=&to=&encounterRid=`): `from` / `to` are ISO date-times (with
  offset); default the last 7 days, at most 90 days (else 422 on `from`; `from` after `to` is
  422). `series` is oldest first, one point per reading time and encounter (each with
  `encounterRid`); `latest` is the newest value of each vital in the window (left out when
  there is none). `earlyWarningScore` is NEWS2 at the end of the window (`band` as on the
  summary); `null` when a parameter is missing: show "not enough data", never compute it.
- **Diagnoses tab** (`/diagnoses?status=`): every encounter, newest first; `status` active |
  resolved | entered-in-error (comma-separated; default active,resolved). `recordedByDisplay`
  is the clinician's name.
- **Appointments tab** (`/appointments?when=`): `upcoming` (default; start from now, soonest
  first), `past` or `all` (newest first); `from` / `to` dates; `status` is FHIR
  Appointment.status: booked (scheduled or moved), arrived, fulfilled, cancelled, noshow.
- **Allergies tab and writes**:
  - `GET .../allergies`: `status` as in the table above, `items` (entered-in-error left out),
    `assertion` = the active NKA / NKDA (with `assertedByDisplay`), `null` when none.
  - `POST .../allergies` takes **either** `{ "assertion": "NKA" | "NKDA" }` **or** an allergy
    (`substance` in SNOMED CT with `display { en, ar }`, plus type, category, criticality,
    clinicalStatus (default active), verificationStatus (default unconfirmed), reaction,
    reactionSeverity, onset); both or neither is 422. Recording NKA / NKDA while an allergy is
    active is 409 `CONFLICT`: offer "mark the allergy inactive / resolved / entered in error"
    instead. A new active allergy ends the NKA / NKDA assertion automatically.
  - `PATCH /pmr/allergies/{allergyRid}` with `version` and clinicalStatus and / or
    verificationStatus. `entered-in-error` removes the allergy everywhere and is final (409
    `INVALID_STATUS_TRANSITION`); send it without clinicalStatus. If the last allergy goes, the
    status is NR again (the old NKA does not come back): ask the clinician to record NKA.
  - `encounterRid` (optional on POST) must be an open encounter of the patient (409
    `ENCOUNTER_CLOSED` otherwise).
- **Medications tab and writes**: FHIR MedicationStatement. `status` active | completed |
  stopped | on-hold | intended | unknown | not-taken | entered-in-error; the list leaves out
  entered-in-error unless `?status=entered-in-error`. Show `display`, `dose` and `route` (ready
  to show); `drug`, `doseQuantity` and `routeCode` are for integration. `[]` means nothing is
  recorded: show "No medications recorded", never "No medications". `POST .../medications`
  (drug ATC `http://www.whocc.no/atc` or SFDA, dose in UCUM, route in SNOMED CT) and
  `PATCH /pmr/medications/{medicationRid}` (`version`, `status` and / or `end`; end before start
  422; entered-in-error final) need `MEDICATION_CREATE`.
- **Update details** (`PATCH /pmr/patients/{patientRid}`, the `UPDATE_DETAILS` action): send
  only what changed plus the banner's `version`. `name.en` / `name.ar` are `{ given, family }`;
  `sex` M | F | O | U; `phone` is the mobile number (other contact data is kept);
  `nationalityIso2` only with `PMR_VIEW_NATIONALITY` (403 otherwise).
- **Identity verification** (GAP-003): `POST .../identity-verification` with `{ method,
  version }`, `method` being the HL7 v2 table 0203 type of an identifier the patient has (NI
  national id, PRC iqama, PPN passport, MB insurance member id; anything else 422). The banner's
  `identityVerified` becomes true and the board's `variants.unidentified` false. To undo a
  mistake, `DELETE` the same path with `{ version }` (200 with the new version; not verified →
  409 `INVALID_STATUS_TRANSITION`). Both change the patient's `version`: use the returned one.
- **Alerts** (FHIR Flag): `POST .../flags` with `code` V | I | F | D, optional `detail { en, ar }`
  (replaces the default label) and `periodStart` / `periodEnd` (the alert disappears after
  `periodEnd`). The server sets the category and SNOMED code. `N` (name alert) is set only by the
  system (422 by hand). A second active alert with the same letter is 409 `CONFLICT`. End or
  correct one with `PATCH /pmr/flags/{flagRid}` `{ version, status: inactive | entered-in-error |
  active }`, using `rid` / `version` from the banner's `alerts`. An active V alert marks the
  patient VIP and ending it removes the mark; a V without `rid` comes from the VIP mark set in the
  EMR and cannot be ended from the PMR.
- **Action bar** (one endpoint per `availableActions` button):

  | Button | Endpoint | Permission | EMR errors it can return besides the common ones |
  |---|---|---|---|
  | `NEW_ORDER` | `POST /pmr/encounters/{encounterRid}/orders` | `LABORATORY_CREATE` (lab) / `RADIOLOGY_CREATE` (rad) | `ORDER_NUMBER_EXISTS` (retry) |
  | `RECORD_VITALS` | `POST /pmr/encounters/{encounterRid}/vitals` | `VITALS_CREATE` | – |
  | `ADD_DIAGNOSIS` | `POST /pmr/encounters/{encounterRid}/diagnoses` | `DIAGNOSIS_CREATE` | 409 `CONFLICT` (second active primary) |
  | `BOOK_APPOINTMENT` | `POST /pmr/patients/{patientRid}/appointments` | `APPOINTMENT_MGMT_CREATE` | 409 `SLOT_TAKEN` |
  | `TRANSFER` | `POST /pmr/encounters/{encounterRid}/transfer` | `ADT_MGMT_UPDATE` | 409 `NOT_ADMITTED` |
  | `DISCHARGE` | `POST /pmr/encounters/{encounterRid}/discharge` | `ADT_MGMT_UPDATE` | 409 `NOT_ADMITTED` |

  - The server applies the same rules as `availableActions`, so a button shown as enabled
    normally succeeds. Common errors: 403 `FORBIDDEN` (permission), 409 `PATIENT_DECEASED`,
    409 `ENCOUNTER_CLOSED`, 422 `VALIDATION_FAILED` (`errors[].field` uses the PMR field names),
    404 `NOT_FOUND` (another tenant's record). After any 409, reload the banner: its
    `availableActions` tells you what is still possible.
  - Send `patientRid` (from the banner) in every encounter action; a different patient is 422.
  - Order and appointment numbers are generated by the server; the caller is the ordering
    provider / diagnosing clinician. Appointment `provider` is a `userId` from
    `/pmr/practitioners`. Booking uses the banner's encounter (send `encounterRid`): a patient
    whose latest encounter is closed cannot book from the PMR yet (409 `ENCOUNTER_CLOSED`).
  - Vitals answer `{ rids, point, flags, critical }`: show `flags` (HL7 0078) next to the values
    at once and warn when `critical` is true.
  - **Transfer is within the encounter's branch only** for now: leave `toBranchId` out or send
    the encounter's branch (another branch is 422). Ward, room and bed are free text until the
    location catalogue.
  - Discharge `disposition`: `home`, `transfer-out`, `against-advice`, `expired` (records the
    patient as deceased), `other` (needs `note`). Afterwards the encounter is closed and the
    banner offers only `LATE_ENTRY`.
  - The banner shows the change on the next load; the board within about 5 seconds.
- **Not produced yet**: name alerts (N, sprint 4), coverage and pre-authorization (NPHIES
  phase), late entries (`LATE_ENTRY` button), acknowledging critical results from the PMR (use
  the EMR endpoint), and cross-branch transfer.
- **Audit**: opening a banner records a "viewed record" event (VIEW_RECORD) in the audit log,
  at most once per user, patient and encounter every 15 minutes. Nothing for the UI to do.

## 14. Where else to look

- **Module files** in this folder: every endpoint with its permission, request and response
  fields, examples and errors. Start from [README.md](README.md).
- **Swagger UI** on the running server: `/swagger-ui.html`. Pick the group in the top-right
  selector (`core`, `emr`, `fhir`). The raw OpenAPI specs are at `/api-docs/core`,
  `/api-docs/emr` and `/api-docs/fhir`. To try calls there, sign in with `POST /auth/login` in
  the core group first; the browser keeps the cookie.
- **Bruno collection** in [`collection/`](collection/): open the folder in Bruno, pick the
  `local` or `render` environment, set `username`/`password` as secret variables (never commit
  them), run **Auth / Login**, then any request.
- **What changed:** [../CHANGELOG.md](../CHANGELOG.md).
