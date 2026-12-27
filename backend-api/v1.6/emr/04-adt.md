# EMR — ADT (admit, register, pre-admit, transfer, discharge)

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Admission, outpatient/emergency registration, pre-admission, transfer, discharge and cancelling an admission (HL7 ADT events A01, A04, A05, A02, A03, A11), and a patient's admissions.

**Rules the screens rely on** (state table, what each event needs and changes, deceased patients, location): [integration guide §11](../integration-guide.md#11-adt-vitals-and-diagnoses-rules-the-screens-rely-on).

- Admit, register and pre-admit take `encounterRid` for an existing encounter, **or** `patientRid` + `visitNumber` to create the encounter in the same call.
- Event times you leave out default to now; times in the future are 422 (2 minutes of clock difference allowed).
- An admitted encounter is closed only through discharge or cancel admission; the encounter status endpoint answers 409 for it.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/adt/admit`](#post-emr-adt-admit) | `ADT_MGMT_CREATE` | Admit an inpatient (A01) |
| `POST` | [`/api/v1/emr/adt/register`](#post-emr-adt-register) | `ADT_MGMT_CREATE` | Register an outpatient or emergency visit (A04) |
| `POST` | [`/api/v1/emr/adt/preadmit`](#post-emr-adt-preadmit) | `ADT_MGMT_CREATE` | Pre-admit a patient (A05) |
| `POST` | [`/api/v1/emr/adt/transfer`](#post-emr-adt-transfer) | `ADT_MGMT_UPDATE` | Transfer an admitted patient (A02) |
| `POST` | [`/api/v1/emr/adt/discharge`](#post-emr-adt-discharge) | `ADT_MGMT_UPDATE` | Discharge an admitted patient (A03) |
| `PATCH` | [`/api/v1/emr/adt/admit/{rid}/cancel`](#patch-emr-adt-admit-rid-cancel) | `ADT_MGMT_DELETE` | Cancel an admission (A11) |
| `GET` | [`/api/v1/emr/patients/{rid}/admissions`](#get-emr-patients-rid-admissions) | `ADT_MGMT_CREATE` or `PATIENT_MGMT_READ` | List a patient's admissions |

## Details

<a id="post-emr-adt-admit"></a>
### Admit an inpatient (A01)

`POST /api/v1/emr/adt/admit`

Creates the admission (ACTIVE) and sets the encounter to class I, IN_PROGRESS, with admissionDatetime = admitDatetime (default now).

| | |
|---|---|
| Permission | `ADT_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [AdmissionResponse](#admissionresponse) |
| Request body | [AdmitRequest](#admitrequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "admitDatetime": "2026-01-15T08:00:00Z",
  "admitSource": "1",
  "admitType": "R",
  "wardCode": "WARD-A",
  "roomCode": "RM-101",
  "bedCode": "BED-A",
  "attendingProviderId": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
  "hospitalService": "MEDICINE"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 300,
    "encounterRid": 200,
    "visitNumber": "VIS-2026-00500",
    "patientRid": 1001,
    "mrn": "MRN-2026-00001",
    "admitDatetime": "2026-01-15T08:00:00Z",
    "admitSource": "1",
    "admitType": "R",
    "wardCode": "WARD-A",
    "roomCode": "RM-101",
    "bedCode": "BED-A",
    "attendingProviderId": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
    "consultingProviderId": null,
    "admittingProviderId": null,
    "hospitalService": "MEDICINE",
    "vipIndicator": null,
    "admitStatus": "ACTIVE",
    "encounterStatus": "IN_PROGRESS",
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T08:00:02Z",
    "updatedAt": null,
    "patientType": null,
    "attendingDisplay": {
      "en": "Khalid Al-Harbi",
      "ar": "خالد الحربي"
    }
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 409 | `ALREADY_ADMITTED` | open the patient's active admission instead |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 409 | `VISIT_NUMBER_EXISTS` | show under the visit number field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-emr-adt-register"></a>
### Register an outpatient or emergency visit (A04)

`POST /api/v1/emr/adt/register`

patientClass O (outpatient) or E (emergency). Sets the encounter's class; a PLANNED encounter becomes ARRIVED.

| | |
|---|---|
| Permission | `ADT_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [RegistrationResponse](#registrationresponse) |
| Request body | [RegisterRequest](#registerrequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 201,
  "patientRid": 1001,
  "registerDatetime": "2026-01-15T09:00:00Z",
  "patientClass": "O",
  "clinicCode": "CLINIC-OPD-01",
  "visitReason": "Follow-up diabetes",
  "attendingProviderId": "DR002",
  "patientType": "DC",
  "arrivalMode": "WALK_IN"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 301,
    "encounterRid": 201,
    "visitNumber": "VIS-2026-00501",
    "patientRid": 1001,
    "registerDatetime": "2026-01-15T09:00:00Z",
    "patientClass": "O",
    "clinicCode": "CLINIC-OPD-01",
    "visitReason": "Follow-up diabetes",
    "attendingProviderId": "DR002",
    "triageCategory": null,
    "arrivalMode": "WALK_IN",
    "registerStatus": "ACTIVE",
    "encounterStatus": "ARRIVED",
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T09:00:01Z",
    "patientType": "DC",
    "attendingDisplay": {
      "en": "DR002",
      "ar": "DR002"
    }
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 409 | `ALREADY_ADMITTED` | open the patient's active admission instead |
| 409 | `CONFLICT` | reload and show the message |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 409 | `VISIT_NUMBER_EXISTS` | show under the visit number field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-emr-adt-preadmit"></a>
### Pre-admit a patient (A05)

`POST /api/v1/emr/adt/preadmit`

Addition to the API document. Records a planned admission (PENDING) on a PLANNED encounter (class becomes P); admitting the encounter later marks it ADMITTED.

| | |
|---|---|
| Permission | `ADT_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [PreadmissionResponse](#preadmissionresponse) |
| Request body | [PreadmitRequest](#preadmitrequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 1001,
  "visitNumber": "VIS-2026-00502",
  "plannedAdmitDate": "2026-01-20",
  "plannedWard": "WARD-B",
  "plannedProcedure": "Knee replacement",
  "attendingProviderId": "DR003"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 304,
    "encounterRid": 202,
    "visitNumber": "VIS-2026-00502",
    "patientRid": 1001,
    "preadmitDatetime": "2026-01-15T09:32:00Z",
    "plannedAdmitDate": "2026-01-20",
    "plannedWard": "WARD-B",
    "plannedProcedure": "Knee replacement",
    "attendingProviderId": "DR003",
    "preadmitStatus": "PENDING",
    "encounterStatus": "PLANNED",
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T09:32:00Z"
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 409 | `INVALID_STATUS_TRANSITION` | reload; offer only the allowed next statuses |
| 409 | `CONFLICT` | reload and show the message |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 409 | `VISIT_NUMBER_EXISTS` | show under the visit number field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-emr-adt-transfer"></a>
### Transfer an admitted patient (A02)

`POST /api/v1/emr/adt/transfer`

Needs an active admission on the encounter (409 NOT_ADMITTED). fromWard/fromRoom/fromBed default to the admission's current location; at least one of toWard, toRoom, toBed is required. The admission moves to the new location (a new ward clears room and bed unless given; a new room clears the bed). transferDatetime (default now) cannot be in the future, before the admission or before the latest transfer (422).

| | |
|---|---|
| Permission | `ADT_MGMT_UPDATE` |
| Success | `201 Created` — envelope → `data`: [TransferResponse](#transferresponse) |
| Request body | [TransferRequest](#transferrequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "transferDatetime": "2026-01-16T14:00:00Z",
  "toWard": "WARD-B",
  "toBed": "BED-C",
  "transferReason": "Intensive monitoring required"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 302,
    "encounterRid": 200,
    "patientRid": 1001,
    "admitRid": 300,
    "transferDatetime": "2026-01-16T14:00:00Z",
    "fromWard": "WARD-A",
    "fromRoom": "RM-101",
    "fromBed": "BED-A",
    "toWard": "WARD-B",
    "toRoom": null,
    "toBed": "BED-C",
    "transferReason": "Intensive monitoring required",
    "attendingProviderId": null,
    "transferStatus": "COMPLETED",
    "entrySource": "MANUAL",
    "admissionVersion": 1,
    "createdAt": "2026-01-16T14:00:01Z"
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 409 | `NOT_ADMITTED` | reload; admit the patient first |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-emr-adt-discharge"></a>
### Discharge an admitted patient (A03)

`POST /api/v1/emr/adt/discharge`

Needs an active admission on the encounter (409 NOT_ADMITTED). Sets the encounter FINISHED with dischargeDatetime (default now; not in the future, not before the admission or the latest transfer, else 422) and the admission DISCHARGED. lengthOfStayDays defaults to the calendar days (UTC) since admission. dischargeCondition EXPIRED (or disposition 20) records the patient as deceased: later clinical writes are 409 PATIENT_DECEASED. An ADT_A03 notification is queued.

| | |
|---|---|
| Permission | `ADT_MGMT_UPDATE` |
| Success | `201 Created` — envelope → `data`: [DischargeResponse](#dischargeresponse) |
| Request body | [DischargeRequest](#dischargerequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "dischargeDatetime": "2026-01-20T11:00:00Z",
  "dischargeDisposition": "01",
  "dischargeCondition": "GOOD"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 303,
    "encounterRid": 200,
    "patientRid": 1001,
    "admitRid": 300,
    "dischargeDatetime": "2026-01-20T11:00:00Z",
    "dischargeDisposition": "01",
    "dischargeToLocation": null,
    "lengthOfStayDays": 5,
    "attendingProviderId": "DR001",
    "dischargeCondition": "GOOD",
    "dischargeStatus": "COMPLETED",
    "encounterStatus": "FINISHED",
    "entrySource": "MANUAL",
    "createdAt": "2026-01-20T11:00:01Z"
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 409 | `NOT_ADMITTED` | reload; admit the patient first |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-emr-adt-admit-rid-cancel"></a>
### Cancel an admission (A11)

`PATCH /api/v1/emr/adt/admit/{rid}/cancel`

Only an ACTIVE admission (else 409 INVALID_STATUS_TRANSITION). The admission and its encounter become CANCELLED (also from IN_PROGRESS: an ADT-only transition). cancelReason is required and written to the admission log (event A11). Send version from the last read.

| | |
|---|---|
| Permission | `ADT_MGMT_DELETE` |
| Success | `200 OK` — envelope → `data`: [AdmissionResponse](#admissionresponse) |
| Request body | [CancelAdmitRequest](#canceladmitrequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "cancelReason": "Patient refused admission",
  "version": 0
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 300,
    "encounterRid": 200,
    "visitNumber": "VIS-2026-00500",
    "patientRid": 1001,
    "mrn": "MRN-2026-00001",
    "admitDatetime": "2026-01-15T08:00:00Z",
    "admitSource": "1",
    "admitType": "R",
    "wardCode": "WARD-A",
    "roomCode": "RM-101",
    "bedCode": "BED-A",
    "attendingProviderId": "DR001",
    "consultingProviderId": null,
    "admittingProviderId": null,
    "hospitalService": "MEDICINE",
    "vipIndicator": null,
    "admitStatus": "CANCELLED",
    "encounterStatus": "CANCELLED",
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T08:00:02Z",
    "updatedAt": "2026-01-15T09:32:00Z",
    "patientType": null,
    "attendingDisplay": {
      "en": "DR001",
      "ar": "DR001"
    }
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 409 | `INVALID_STATUS_TRANSITION` | reload; offer only the allowed next statuses |
| 409 | `VERSION_CONFLICT` | reload the record, re-apply the edit, resubmit with the new version |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-patients-rid-admissions"></a>
### List a patient's admissions

`GET /api/v1/emr/patients/{rid}/admissions`

Addition to the API document. Newest first, with status (ACTIVE, DISCHARGED, CANCELLED), the current ward/room/bed and the encounter's visit number and status. Paged: page is 0-based, size 1-100 (default 20).

| | |
|---|---|
| Permission | `ADT_MGMT_CREATE` **or** `PATIENT_MGMT_READ` (any one) |
| Success | `200 OK` — envelope → `data`: paged [AdmissionResponse](#admissionresponse) |
| Path | `rid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `page` | integer | no | 0-based page |
| `size` | integer | no | Page size, 1-100, default 20 |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "content": [
      {
        "rid": 300,
        "encounterRid": 200,
        "visitNumber": "VIS-2026-00500",
        "patientRid": 1001,
        "mrn": "MRN-2026-00001",
        "admitDatetime": "2026-01-15T08:00:00Z",
        "admitSource": "1",
        "admitType": "R",
        "wardCode": "WARD-B",
        "roomCode": null,
        "bedCode": "BED-C",
        "attendingProviderId": "DR001",
        "consultingProviderId": null,
        "admittingProviderId": null,
        "hospitalService": "MEDICINE",
        "vipIndicator": null,
        "admitStatus": "DISCHARGED",
        "encounterStatus": "FINISHED",
        "entrySource": "MANUAL",
        "version": 2,
        "createdAt": "2026-01-15T08:00:02Z",
        "updatedAt": "2026-01-20T11:00:01Z",
        "patientType": null,
        "attendingDisplay": {
          "en": "DR001",
          "ar": "DR001"
        }
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "last": true
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### AdmissionResponse

An admission (emr_adt_admit) with its encounter's visit number, status and patientType (DC = day case). attendingDisplay: names of attendingProviderId (GAP-011). wardCode/roomCode/bedCode are the current location (updated by transfers).

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `visitNumber` | string |
| `patientRid` | integer |
| `mrn` | string |
| `admitDatetime` | string (date-time, UTC) |
| `admitSource` | string |
| `admitType` | string |
| `wardCode` | string |
| `roomCode` | string |
| `bedCode` | string |
| `attendingProviderId` | string |
| `consultingProviderId` | string |
| `admittingProviderId` | string |
| `hospitalService` | string |
| `vipIndicator` | string |
| `admitStatus` | string |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |
| `patientType` | string |
| `attendingDisplay` | [LocalizedText](#localizedtext) |

### AdmitRequest

(HL7 A01, API document section 4). admitDatetime defaults to now.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `admitDatetime` | string (date-time, UTC) | no |  |
| `patientType` | string | no | patientType must be DC (day case, HL7 PV1-18); HL7 PV1-18 Patient Type: DC = day case (PMR class DC, FHIR Encounter.class SS). Optional. |
| `admitSource` | string | no | length ≤ 10 |
| `admitType` | string | no | length ≤ 10 |
| `wardCode` | string | no | length ≤ 20 |
| `roomCode` | string | no | length ≤ 20 |
| `bedCode` | string | no | length ≤ 20 |
| `attendingProviderId` | string | no | length ≤ 50; A core.users id of the tenant (GAP-011; responses add attendingDisplay), or free text. |
| `consultingProviderId` | string | no | length ≤ 50 |
| `admittingProviderId` | string | no | length ≤ 50 |
| `hospitalService` | string | no | length ≤ 20 |
| `vipIndicator` | string | no | length ≤ 5 |

### RegistrationResponse

An outpatient / emergency registration (emr_adt_register), with its encounter's patientType (DC = day case) and attendingDisplay (GAP-011).

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `visitNumber` | string |
| `patientRid` | integer |
| `registerDatetime` | string (date-time, UTC) |
| `patientClass` | string |
| `clinicCode` | string |
| `visitReason` | string |
| `attendingProviderId` | string |
| `triageCategory` | string |
| `arrivalMode` | string |
| `registerStatus` | string |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `patientType` | string |
| `attendingDisplay` | [LocalizedText](#localizedtext) |

### RegisterRequest

HL7 A04: outpatient (O) or emergency (E) visit. registerDatetime defaults to now.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `registerDatetime` | string (date-time, UTC) | no |  |
| `patientClass` | string | **yes** | patientClass must be O (outpatient) or E (emergency) |
| `patientType` | string | no | patientType must be DC (day case, HL7 PV1-18); HL7 PV1-18 Patient Type: DC = day case (PMR class DC, FHIR Encounter.class SS). Optional. |
| `clinicCode` | string | no | length ≤ 20 |
| `visitReason` | string | no | length ≤ 500 |
| `attendingProviderId` | string | no | length ≤ 50; A core.users id of the tenant (GAP-011; responses add attendingDisplay), or free text. |
| `triageCategory` | string | no | triageCategory must be P1 to P5 |
| `arrivalMode` | string | no | arrivalMode must be WALK_IN, AMBULANCE or TRANSFER |

### PreadmissionResponse

A pre-admission (emr_adt_preadmit).

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `visitNumber` | string |
| `patientRid` | integer |
| `preadmitDatetime` | string (date-time, UTC) |
| `plannedAdmitDate` | string (date, yyyy-MM-dd) |
| `plannedWard` | string |
| `plannedProcedure` | string |
| `attendingProviderId` | string |
| `preadmitStatus` | string |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |

### PreadmitRequest

(HL7 A05, an addition to the API document; fields from blueprint page 9). preadmitDatetime defaults to now.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `preadmitDatetime` | string (date-time, UTC) | no |  |
| `plannedAdmitDate` | string (date, yyyy-MM-dd) | no |  |
| `plannedWard` | string | no | length ≤ 20 |
| `plannedProcedure` | string | no | length ≤ 200 |
| `attendingProviderId` | string | no | length ≤ 50 |

### TransferResponse

A transfer (emr_adt_transfer) and the admission it moved.

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `patientRid` | integer |
| `admitRid` | integer |
| `transferDatetime` | string (date-time, UTC) |
| `fromWard` | string |
| `fromRoom` | string |
| `fromBed` | string |
| `toWard` | string |
| `toRoom` | string |
| `toBed` | string |
| `transferReason` | string |
| `attendingProviderId` | string |
| `transferStatus` | string |
| `entrySource` | string |
| `admissionVersion` | integer |
| `createdAt` | string (date-time, UTC) |

### TransferRequest

(HL7 A02). from* default to the admission's current location; at least one of toWard, toRoom, toBed is required. transferDatetime defaults to now.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `transferDatetime` | string (date-time, UTC) | no |  |
| `fromWard` | string | no | length ≤ 20 |
| `fromRoom` | string | no | length ≤ 20 |
| `fromBed` | string | no | length ≤ 20 |
| `toWard` | string | no | length ≤ 20 |
| `toRoom` | string | no | length ≤ 20 |
| `toBed` | string | no | length ≤ 20 |
| `transferReason` | string | no | length ≤ 200 |
| `attendingProviderId` | string | no | length ≤ 50 |

### DischargeResponse

A discharge (emr_adt_discharge); the encounter is FINISHED and the admission DISCHARGED.

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `patientRid` | integer |
| `admitRid` | integer |
| `dischargeDatetime` | string (date-time, UTC) |
| `dischargeDisposition` | string |
| `dischargeToLocation` | string |
| `lengthOfStayDays` | integer |
| `attendingProviderId` | string |
| `dischargeCondition` | string |
| `dischargeStatus` | string |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `entrySource` | string |
| `createdAt` | string (date-time, UTC) |

### DischargeRequest

(HL7 A03). dischargeDatetime defaults to now; lengthOfStayDays is computed when left out. dischargeCondition EXPIRED (or disposition 20) records the patient as deceased.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `dischargeDatetime` | string (date-time, UTC) | no |  |
| `dischargeDisposition` | string | no | length ≤ 10 |
| `dischargeToLocation` | string | no | length ≤ 100 |
| `lengthOfStayDays` | integer | no | Positive |
| `attendingProviderId` | string | no | length ≤ 50 |
| `dischargeNote` | string | no | length ≤ 500 |
| `dischargeCondition` | string | no | dischargeCondition must be GOOD, FAIR, POOR or EXPIRED |

### CancelAdmitRequest

(HL7 A11). version is optional but the screens should send it (stale → 409 VERSION_CONFLICT). updatedBy is ignored (the caller is recorded).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `cancelReason` | string | **yes** | length ≤ 200 |
| `version` | integer | no |  |

### LocalizedText

A text in both UI languages: { en, ar }. Either may be null when not recorded.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
