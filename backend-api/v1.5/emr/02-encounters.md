# EMR — Encounters

> API **v1.5** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Open an encounter (visit) for a patient, list a patient's encounters, and move an encounter through its statuses.

**Status flow**

```
PLANNED ──► ARRIVED ──► IN_PROGRESS ──► FINISHED
   │            │
   └────────────┴──► CANCELLED
```

Any other change answers 409 `INVALID_STATUS_TRANSITION`. `patientClass` uses HL7 table 0004: `E` emergency, `I` inpatient, `O` outpatient, `P` pre-admit, `R` recurring, `B` obstetrics, `C` commercial, `N` not applicable, `U` unknown.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/encounters`](#post-emr-encounters) | `ENCOUNTER_MGMT_CREATE` | Create an encounter |
| `GET` | [`/api/v1/emr/patients/{rid}/encounters`](#get-emr-patients-rid-encounters) | `ENCOUNTER_MGMT_READ` | List a patient's encounters |
| `PATCH` | [`/api/v1/emr/encounters/{rid}/status`](#patch-emr-encounters-rid-status) | `ENCOUNTER_MGMT_UPDATE` | Change encounter status |

## Details

<a id="post-emr-encounters"></a>
### Create an encounter

`POST /api/v1/emr/encounters`

Any patient class. The patient (patientRid or mrn) must belong to the caller's tenant. Branch: X-Branch-Id header, else branchId in the body (one is required). facilityCode defaults to the branch code. Starts PLANNED unless encounterStatus is ARRIVED or IN_PROGRESS.

| | |
|---|---|
| Permission | `ENCOUNTER_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [EncounterCreatedResponse](#encountercreatedresponse) |
| Request body | [EncounterCreateRequest](#encountercreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 1,
  "mrn": "MRN-2026-00001",
  "visitNumber": "VIS-2026-00101",
  "patientClass": "O",
  "encounterType": "ROUTINE",
  "encounterStatus": "PLANNED",
  "branchId": "5f1c2b3a-7d4e-4a8b-9c6d-1e2f3a4b5c6d",
  "attendingProvider": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
  "patientType": null,
  "primaryDiagnosis": "J18.9"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 21,
    "visitNumber": "VIS-2026-00101",
    "fhirId": "encounter-21",
    "encounterStatus": "PLANNED",
    "version": 0,
    "patientType": null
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
| 409 | `VISIT_NUMBER_EXISTS` | show under the visit number field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-patients-rid-encounters"></a>
### List a patient's encounters

`GET /api/v1/emr/patients/{rid}/encounters`

Newest first (admission time, then creation time). Paged: page is 0-based, size 1-100 (default 20).

| | |
|---|---|
| Permission | `ENCOUNTER_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: paged [EncounterResponse](#encounterresponse) |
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
        "rid": 21,
        "fhirId": "encounter-21",
        "visitNumber": "VIS-2026-00101",
        "patientRid": 1,
        "mrn": "MRN-2026-00001",
        "patientClass": "O",
        "encounterType": "ROUTINE",
        "encounterStatus": "ARRIVED",
        "admissionDatetime": "2026-01-15T09:40:00Z",
        "dischargeDatetime": null,
        "facilityCode": "AMM-HQ",
        "branchId": "5f1c2b3a-7d4e-4a8b-9c6d-1e2f3a4b5c6d",
        "attendingProvider": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
        "referringProvider": null,
        "primaryDiagnosis": "J18.9",
        "entrySource": "MANUAL",
        "version": 1,
        "createdAt": "2026-01-15T09:32:00Z",
        "updatedAt": "2026-01-15T09:40:00Z",
        "patientType": null,
        "attendingDisplay": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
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


<a id="patch-emr-encounters-rid-status"></a>
### Change encounter status

`PATCH /api/v1/emr/encounters/{rid}/status`

Allowed: PLANNED → ARRIVED → IN_PROGRESS → FINISHED; CANCELLED from PLANNED or ARRIVED. Anything else is 409 INVALID_STATUS_TRANSITION. An encounter with an active admission is closed through ADT: FINISHED or CANCELLED here is 409 INVALID_STATUS_TRANSITION (use POST /emr/adt/discharge or PATCH /emr/adt/admit/{rid}/cancel). ARRIVED/IN_PROGRESS set admissionDatetime and FINISHED sets dischargeDatetime when empty. version is optional (the API document has none) but the screens should always send it: a stale version is 409 VERSION_CONFLICT. Writes a STATUS_CHANGE row to the encounter log.

| | |
|---|---|
| Permission | `ENCOUNTER_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [EncounterStatusResponse](#encounterstatusresponse) |
| Request body | [EncounterStatusRequest](#encounterstatusrequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "status": "ARRIVED",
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
    "rid": 21,
    "encounterStatus": "ARRIVED",
    "version": 1,
    "admissionDatetime": "2026-01-15T09:40:00Z",
    "dischargeDatetime": null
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


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### EncounterCreatedResponse

{ rid, visitNumber } plus fhirId, status, version and patientType.

| Field | Type |
|---|---|
| `rid` | integer |
| `visitNumber` | string |
| `fhirId` | string |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `version` | integer |
| `patientType` | string |

### EncounterCreateRequest

The patient is given by patientRid or mrn (at least one; when both are sent they must match). branchId is used when the X-Branch-Id header is not sent. facilityCode defaults to the branch code. entrySource is ignored (MANUAL).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | no |  |
| `mrn` | string | no | length ≤ 20 |
| `visitNumber` | string | **yes** | length ≤ 50 |
| `patientClass` | string | **yes** | patientClass must be one of E, I, O, P, R, B, C, N, U (HL7 table 0004) |
| `encounterType` | string | no | length ≤ 50 |
| `patientType` | string | no | patientType must be DC (day case, HL7 PV1-18); HL7 PV1-18 Patient Type: DC = day case (PMR class DC, FHIR Encounter.class SS). Optional. |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` | no | PLANNED (default), ARRIVED or IN_PROGRESS. |
| `admissionDatetime` | string (date-time, UTC) | no | Defaults to now unless the encounter is created PLANNED. |
| `facilityCode` | string | no | length ≤ 20 |
| `branchId` | string (uuid) | no |  |
| `attendingProvider` | string | no | length ≤ 50; A core.users id of the tenant (GAP-011; responses add attendingDisplay), or free text. |
| `referringProvider` | string | no | length ≤ 50 |
| `primaryDiagnosis` | string | no | length ≤ 20 |

### EncounterResponse

One encounter (list on the patient profile). patientType DC = day case (HL7 PV1-18). attendingDisplay: the attending user's names when attendingProvider is a user id of the tenant, else attendingProvider itself in both languages; null without an attending.

| Field | Type |
|---|---|
| `rid` | integer |
| `fhirId` | string |
| `visitNumber` | string |
| `patientRid` | integer |
| `mrn` | string |
| `patientClass` | string |
| `encounterType` | string |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `admissionDatetime` | string (date-time, UTC) |
| `dischargeDatetime` | string (date-time, UTC) |
| `facilityCode` | string |
| `branchId` | string (uuid) |
| `attendingProvider` | string |
| `referringProvider` | string |
| `primaryDiagnosis` | string |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |
| `patientType` | string |
| `attendingDisplay` | [LocalizedText](#localizedtext) |

### EncounterStatusResponse

{ rid, encounterStatus } plus version and times.

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterStatus` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` |
| `version` | integer |
| `admissionDatetime` | string (date-time, UTC) |
| `dischargeDatetime` | string (date-time, UTC) |

### EncounterStatusRequest

version is optional: when sent and stale the call fails with 409 VERSION_CONFLICT. updatedBy from the API document is ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `status` | string: `PLANNED`, `ARRIVED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` | **yes** |  |
| `version` | integer | no |  |

### LocalizedText

A text in both UI languages: { en, ar }. Either may be null when not recorded.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
