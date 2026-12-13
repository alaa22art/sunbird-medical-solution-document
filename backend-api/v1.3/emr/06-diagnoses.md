# EMR — Diagnoses

> API **v1.3** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Add ICD-10 diagnoses to an encounter, list them, and change their status.

Types: `PRIMARY`, `SECONDARY`, `ADMITTING`, `WORKING`, `DISCHARGE`; only one ACTIVE PRIMARY per encounter. Status: `ACTIVE` ↔ `RESOLVED`; `ENTERED_IN_ERROR` is final (hide it or show it struck through). Codes are stored upper-case; `description` is `{ en, ar }`.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/diagnoses`](#post-emr-diagnoses) | `DIAGNOSIS_CREATE` | Add a diagnosis |
| `GET` | [`/api/v1/emr/encounters/{rid}/diagnoses`](#get-emr-encounters-rid-diagnoses) | `DIAGNOSIS_READ` | List an encounter's diagnoses |
| `PATCH` | [`/api/v1/emr/diagnoses/{rid}/status`](#patch-emr-diagnoses-rid-status) | `DIAGNOSIS_CREATE` | Change a diagnosis' status |

## Details

<a id="post-emr-diagnoses"></a>
### Add a diagnosis

`POST /api/v1/emr/diagnoses`

Addition to the API document. ICD-10(-AM) code (e.g. E11.9, stored upper-case), description in English (required) and Arabic, type PRIMARY / SECONDARY / ADMITTING / WORKING / DISCHARGE, optional rank and onset date. Starts ACTIVE. One ACTIVE PRIMARY per encounter (409 CONFLICT). The encounter must be open and the patient living.

| | |
|---|---|
| Permission | `DIAGNOSIS_CREATE` |
| Success | `201 Created` — envelope → `data`: [DiagnosisResponse](#diagnosisresponse) |
| Request body | [DiagnosisCreateRequest](#diagnosiscreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "diagnosisCode": "E11.9",
  "diagnosisDesc": "Type 2 diabetes mellitus without complications",
  "diagnosisDescAr": "داء السكري من النوع 2 بدون مضاعفات",
  "diagnosisType": "PRIMARY",
  "diagnosisRank": 1,
  "onsetDate": "2020-06-01",
  "diagnosedBy": "DR001"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 800,
    "encounterRid": 200,
    "patientRid": 1001,
    "diagnosisCode": "E11.9",
    "diagnosisDesc": "Type 2 diabetes mellitus without complications",
    "diagnosisDescAr": "داء السكري من النوع 2 بدون مضاعفات",
    "description": {
      "en": "Type 2 diabetes mellitus without complications",
      "ar": "داء السكري من النوع 2 بدون مضاعفات"
    },
    "diagnosisType": "PRIMARY",
    "diagnosisRank": 1,
    "onsetDate": "2020-06-01",
    "diagnosedBy": "DR001",
    "diagnosisStatus": "ACTIVE",
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": null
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
| 409 | `CONFLICT` | reload and show the message |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-encounters-rid-diagnoses"></a>
### List an encounter's diagnoses

`GET /api/v1/emr/encounters/{rid}/diagnoses`

Addition to the API document. Newest first, all statuses (the screen may hide ENTERED_IN_ERROR). Paged: page is 0-based, size 1-100 (default 20).

| | |
|---|---|
| Permission | `DIAGNOSIS_READ` |
| Success | `200 OK` — envelope → `data`: paged [DiagnosisResponse](#diagnosisresponse) |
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
        "rid": 800,
        "encounterRid": 200,
        "patientRid": 1001,
        "diagnosisCode": "E11.9",
        "diagnosisDesc": "Type 2 diabetes mellitus without complications",
        "diagnosisDescAr": "داء السكري من النوع 2 بدون مضاعفات",
        "description": {
          "en": "Type 2 diabetes mellitus without complications",
          "ar": "داء السكري من النوع 2 بدون مضاعفات"
        },
        "diagnosisType": "PRIMARY",
        "diagnosisRank": 1,
        "onsetDate": "2020-06-01",
        "diagnosedBy": "DR001",
        "diagnosisStatus": "ACTIVE",
        "entrySource": "MANUAL",
        "version": 0,
        "createdAt": "2026-01-15T09:32:00Z",
        "updatedAt": null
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


<a id="patch-emr-diagnoses-rid-status"></a>
### Change a diagnosis' status

`PATCH /api/v1/emr/diagnoses/{rid}/status`

Addition to the API document. ACTIVE ↔ RESOLVED; ENTERED_IN_ERROR from either and final (anything else is 409 INVALID_STATUS_TRANSITION). version is required (stale → 409 VERSION_CONFLICT). Re-activating a PRIMARY while another PRIMARY is active is 409 CONFLICT. The encounter must be open.

| | |
|---|---|
| Permission | `DIAGNOSIS_CREATE` |
| Success | `200 OK` — envelope → `data`: [DiagnosisResponse](#diagnosisresponse) |
| Request body | [DiagnosisStatusRequest](#diagnosisstatusrequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "status": "RESOLVED",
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
    "rid": 800,
    "encounterRid": 200,
    "patientRid": 1001,
    "diagnosisCode": "E11.9",
    "diagnosisDesc": "Type 2 diabetes mellitus without complications",
    "diagnosisDescAr": "داء السكري من النوع 2 بدون مضاعفات",
    "description": {
      "en": "Type 2 diabetes mellitus without complications",
      "ar": "داء السكري من النوع 2 بدون مضاعفات"
    },
    "diagnosisType": "PRIMARY",
    "diagnosisRank": 1,
    "onsetDate": "2020-06-01",
    "diagnosedBy": "DR001",
    "diagnosisStatus": "RESOLVED",
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": "2026-01-18T10:00:00Z"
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
| 409 | `CONFLICT` | reload and show the message |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### DiagnosisResponse

One diagnosis. description is { en, ar } (diagnosisDesc / diagnosisDescAr).

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `patientRid` | integer |
| `diagnosisCode` | string |
| `diagnosisDesc` | string |
| `diagnosisDescAr` | string |
| `description` | [LocalizedText](#localizedtext) |
| `diagnosisType` | string |
| `diagnosisRank` | integer |
| `onsetDate` | string (date, yyyy-MM-dd) |
| `diagnosedBy` | string |
| `diagnosisStatus` | string: `ACTIVE`, `RESOLVED`, `ENTERED_IN_ERROR` |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |

### DiagnosisCreateRequest

(addition to the API document; columns of emr.emr_diagnoses, blueprint page 21). ICD-10(-AM) code such as E11.9; the description in English (required) and Arabic. entrySource is ignored (MANUAL).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `encounterRid` | integer | **yes** |  |
| `patientRid` | integer | no |  |
| `diagnosisCode` | string | **yes** | diagnosisCode must be an ICD-10 code such as E11 or E11.9 |
| `diagnosisDesc` | string | **yes** | length ≤ 500 |
| `diagnosisDescAr` | string | no | length ≤ 500 |
| `diagnosisType` | string | **yes** | diagnosisType must be one of PRIMARY, SECONDARY, ADMITTING, WORKING, DISCHARGE |
| `diagnosisRank` | integer | no | Positive |
| `onsetDate` | string (date, yyyy-MM-dd) | no | in the past |
| `diagnosedBy` | string | no | length ≤ 50 |

### DiagnosisStatusRequest

version from the last read is required.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `status` | string | **yes** |  |
| `version` | integer | **yes** |  |

### LocalizedText

A text in both UI languages: { en, ar }. Either may be null when not recorded.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
