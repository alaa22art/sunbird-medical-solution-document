# EMR — Vitals

> API **v1.2** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Record a vital sign (LOINC-coded) for an encounter and list an encounter's vitals. The server sets the abnormal/critical flags.

`abnormalFlag` uses HL7 table 0078 (`N`, `L`, `H`, `LL`, `HH`, `A`, `AA`). `isAbnormal` → show amber; `isCritical` (`LL`, `HH`, `AA`) → show red. The built-in adult ranges per LOINC code are in the [integration guide §11](../integration-guide.md#11-adt-vitals-and-diagnoses-rules-the-screens-rely-on).

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/vitals`](#post-emr-vitals) | `VITALS_CREATE` | Record a vital sign |
| `GET` | [`/api/v1/emr/vitals/encounter/{rid}`](#get-emr-vitals-encounter-rid) | `VITALS_READ` | List an encounter's vital signs |

## Details

<a id="post-emr-vitals"></a>
### Record a vital sign

`POST /api/v1/emr/vitals`

One LOINC-coded value (valueNumeric or valueText) for an open encounter of the tenant. observationName and unit default to the known LOINC name/unit. When a built-in adult range applies to the code and unit (heart rate, respiratory rate, SpO2, temperature, blood pressure, glucose; see the integration guide), the system sets abnormalFlag (N, L, H, LL, HH) and referenceRange; otherwise the sent abnormalFlag is kept. LL/HH/AA make isCritical true and fire the VITAL_CRITICAL event on emr.notif. recordedBy is the caller. recordedDatetime defaults to now and cannot be in the future (422).

| | |
|---|---|
| Permission | `VITALS_CREATE` |
| Success | `201 Created` — envelope → `data`: [VitalResponse](#vitalresponse) |
| Request body | [VitalCreateRequest](#vitalcreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "observationCode": "8867-4",
  "valueNumeric": 128,
  "unit": "/min",
  "recordedDatetime": "2026-01-15T08:15:00Z"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 700,
    "encounterRid": 200,
    "patientRid": 1001,
    "observationCode": "8867-4",
    "observationName": "Heart rate",
    "valueNumeric": 128,
    "valueText": null,
    "unit": "/min",
    "referenceRange": "60-100",
    "abnormalFlag": "H",
    "isAbnormal": true,
    "isCritical": false,
    "recordedDatetime": "2026-01-15T08:15:00Z",
    "recordedBy": "3f1c2b4a-5d6e-4f70-8a9b-0c1d2e3f4a5b",
    "deviceId": null,
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T08:15:02Z"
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
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-vitals-encounter-rid"></a>
### List an encounter's vital signs

`GET /api/v1/emr/vitals/encounter/{rid}`

Newest first (recordedDatetime). Paged: page is 0-based, size 1-100 (default 20). Show isCritical in red and isAbnormal in amber.

| | |
|---|---|
| Permission | `VITALS_READ` |
| Success | `200 OK` — envelope → `data`: paged [VitalResponse](#vitalresponse) |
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
        "rid": 701,
        "encounterRid": 200,
        "patientRid": 1001,
        "observationCode": "59408-5",
        "observationName": "Oxygen saturation in Arterial blood by Pulse oximetry",
        "valueNumeric": 86,
        "valueText": null,
        "unit": "%",
        "referenceRange": "95-100",
        "abnormalFlag": "LL",
        "isAbnormal": true,
        "isCritical": true,
        "recordedDatetime": "2026-01-15T08:20:00Z",
        "recordedBy": "3f1c2b4a-5d6e-4f70-8a9b-0c1d2e3f4a5b",
        "deviceId": null,
        "entrySource": "MANUAL",
        "version": 0,
        "createdAt": "2026-01-15T08:20:01Z"
      },
      {
        "rid": 700,
        "encounterRid": 200,
        "patientRid": 1001,
        "observationCode": "8867-4",
        "observationName": "Heart rate",
        "valueNumeric": 128,
        "valueText": null,
        "unit": "/min",
        "referenceRange": "60-100",
        "abnormalFlag": "H",
        "isAbnormal": true,
        "isCritical": false,
        "recordedDatetime": "2026-01-15T08:15:00Z",
        "recordedBy": "3f1c2b4a-5d6e-4f70-8a9b-0c1d2e3f4a5b",
        "deviceId": null,
        "entrySource": "MANUAL",
        "version": 0,
        "createdAt": "2026-01-15T08:15:02Z"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 2,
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

### VitalResponse

One vital sign. isAbnormal: abnormalFlag other than N; isCritical: LL, HH or AA (show critical in red, abnormal in amber).

| Field | Type |
|---|---|
| `rid` | integer |
| `encounterRid` | integer |
| `patientRid` | integer |
| `observationCode` | string |
| `observationName` | string |
| `valueNumeric` | number |
| `valueText` | string |
| `unit` | string |
| `referenceRange` | string |
| `abnormalFlag` | string |
| `isAbnormal` | boolean |
| `isCritical` | boolean |
| `recordedDatetime` | string (date-time, UTC) |
| `recordedBy` | string (uuid) |
| `deviceId` | string |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |

### VitalCreateRequest

one LOINC-coded value. valueNumeric or valueText is required. observationName and unit default to the known LOINC name/unit. recordedBy and entrySource are ignored (the caller; MANUAL).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `encounterRid` | integer | **yes** |  |
| `patientRid` | integer | no |  |
| `observationCode` | string | **yes** | observationCode must be a LOINC code such as 8867-4 |
| `observationName` | string | no | length ≤ 100 |
| `valueNumeric` | number | no |  |
| `valueText` | string | no | length ≤ 200 |
| `unit` | string | no | length ≤ 20 |
| `referenceRange` | string | no | length ≤ 100 |
| `abnormalFlag` | string | no | abnormalFlag must be one of N, L, H, LL, HH, A, AA |
| `recordedDatetime` | string (date-time, UTC) | no | Defaults to now; not in the future (checked in VitalsService, with clock leeway). |
| `deviceId` | string | no | length ≤ 50 |
