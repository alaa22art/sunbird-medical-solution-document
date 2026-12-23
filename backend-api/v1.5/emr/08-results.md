# EMR — Results and critical values

> API **v1.5** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Record a result with its observations (HL7 ORU), read it, list unacknowledged critical results, and acknowledge one.

**Critical results flow:** poll `GET /emr/results/critical` every 60 s on screens that show alerts → the clinician opens the result and presses Acknowledge (`POST /emr/results/{rid}/acknowledge`) → it leaves the list. Observation flags use the same HL7 table as vitals (`isCritical` = `LL`, `HH`, `AA`). Full rules: [integration guide §12](../integration-guide.md#12-orders-results-and-appointments-rules-the-screens-rely-on).

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/results`](#post-emr-results) | `LABORATORY_UPDATE` (LAB) or `RADIOLOGY_UPDATE` (RAD), by the result's type | Record a result (ORU R01) |
| `GET` | [`/api/v1/emr/results/critical`](#get-emr-results-critical) | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read | List critical results not yet acknowledged |
| `GET` | [`/api/v1/emr/results/{rid}`](#get-emr-results-rid) | `LABORATORY_READ` (LAB) or `RADIOLOGY_READ` (RAD), by the result's type | Get a result with its observations |
| `POST` | [`/api/v1/emr/results/{rid}/acknowledge`](#post-emr-results-rid-acknowledge) | LAB result: `LABORATORY_READ` + `LABORATORY_APPROVE`; RAD result: `RADIOLOGY_READ` + `RADIOLOGY_UPDATE` | Acknowledge a critical result |

## Details

<a id="post-emr-results"></a>
### Record a result (ORU R01)

`POST /api/v1/emr/results`

resultType LAB needs LABORATORY_UPDATE, RAD needs RADIOLOGY_UPDATE (403 otherwise). At least one observation; obxSequence unique within the result. abnormalFlag LL, HH or AA marks the observation critical and the result hasCritical: it then appears in GET /results/critical until acknowledged. orderRid (optional) must be an order of the same encounter and type that is not cancelled (422 / 409); the order moves to IN_PROGRESS (resultStatus P) or COMPLETED (F, C), and serviceCode/serviceName default to the order's. resultDatetime defaults to now and cannot be in the future. The encounter must be open and the patient living. fhirId is the FHIR DiagnosticReport id.

| | |
|---|---|
| Permission | `LABORATORY_UPDATE` (LAB) or `RADIOLOGY_UPDATE` (RAD), by the result's type |
| Success | `201 Created` — envelope → `data`: [ResultResponse](#resultresponse) |
| Request body | [ResultCreateRequest](#resultcreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "orderRid": 400,
  "resultType": "LAB",
  "resultStatus": "F",
  "resultDatetime": "2026-01-15T12:00:00Z",
  "fillerOrderNumber": "LAB-55821",
  "performingLab": "CENTRAL-LAB",
  "observations": [
    {
      "obxSequence": 1,
      "valueType": "NM",
      "observationCode": "6690-2",
      "observationName": "WBC",
      "observationValue": "7.2",
      "units": "10*3/uL",
      "referenceRange": "4.5-11.0",
      "abnormalFlag": "N",
      "observationStatus": "F"
    },
    {
      "obxSequence": 2,
      "valueType": "NM",
      "observationCode": "2823-3",
      "observationName": "Potassium",
      "observationValue": "6.8",
      "units": "mmol/L",
      "referenceRange": "3.5-5.1",
      "abnormalFlag": "HH",
      "observationStatus": "F"
    }
  ]
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 500,
    "fhirId": "diagnosticreport-500",
    "encounterRid": 200,
    "patientRid": 1001,
    "patientMrn": "MRN-2026-00001",
    "orderRid": 400,
    "placerOrderNumber": "ORD-2026-001",
    "fillerOrderNumber": "LAB-55821",
    "resultType": "LAB",
    "serviceCode": "58410-2",
    "serviceName": "CBC",
    "resultStatus": "F",
    "resultDatetime": "2026-01-15T12:00:00Z",
    "reportDatetime": null,
    "performingLab": "CENTRAL-LAB",
    "interpretingProvider": null,
    "clinicalInfo": null,
    "hasCritical": true,
    "acknowledgedAt": null,
    "acknowledgedBy": null,
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T12:00:03Z",
    "updatedAt": null,
    "observations": [
      {
        "rid": 700,
        "obxSequence": 1,
        "valueType": "NM",
        "observationCode": "6690-2",
        "observationName": "WBC",
        "observationValue": "7.2",
        "units": "10*3/uL",
        "referenceRange": "4.5-11.0",
        "abnormalFlag": "N",
        "isAbnormal": false,
        "isCritical": false,
        "observationStatus": "F",
        "observationDatetime": null,
        "performingOrg": null
      },
      {
        "rid": 701,
        "obxSequence": 2,
        "valueType": "NM",
        "observationCode": "2823-3",
        "observationName": "Potassium",
        "observationValue": "6.8",
        "units": "mmol/L",
        "referenceRange": "3.5-5.1",
        "abnormalFlag": "HH",
        "isAbnormal": true,
        "isCritical": true,
        "observationStatus": "F",
        "observationDatetime": null,
        "performingOrg": null
      }
    ]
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
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-results-critical"></a>
### List critical results not yet acknowledged

`GET /api/v1/emr/results/critical`

Results of the tenant with a critical value (LL, HH, AA) that nobody has acknowledged, newest first, with patientMrn and the observations. Only categories the caller may read (LAB with LABORATORY_READ, RAD with RADIOLOGY_READ). The screens poll it every 60 seconds (API document). Paged (the API document shows a plain array): page is 0-based, size 1-100 (default 20). patientRid limits the list to one patient: a patient screen must send it rather than filter the tenant-wide list in the browser.

| | |
|---|---|
| Permission | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read |
| Success | `200 OK` — envelope → `data`: paged [ResultResponse](#resultresponse) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `patientRid` | integer | no | Only this patient's critical results |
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
        "rid": 500,
        "fhirId": "diagnosticreport-500",
        "encounterRid": 200,
        "patientRid": 1001,
        "patientMrn": "MRN-2026-00001",
        "orderRid": 400,
        "placerOrderNumber": "ORD-2026-001",
        "fillerOrderNumber": "LAB-55821",
        "resultType": "LAB",
        "serviceCode": "58410-2",
        "serviceName": "CBC",
        "resultStatus": "F",
        "resultDatetime": "2026-01-15T12:00:00Z",
        "reportDatetime": null,
        "performingLab": "CENTRAL-LAB",
        "interpretingProvider": null,
        "clinicalInfo": null,
        "hasCritical": true,
        "acknowledgedAt": null,
        "acknowledgedBy": null,
        "entrySource": "MANUAL",
        "version": 0,
        "createdAt": "2026-01-15T12:00:03Z",
        "updatedAt": null,
        "observations": [
          {
            "rid": 700,
            "obxSequence": 1,
            "valueType": "NM",
            "observationCode": "6690-2",
            "observationName": "WBC",
            "observationValue": "7.2",
            "units": "10*3/uL",
            "referenceRange": "4.5-11.0",
            "abnormalFlag": "N",
            "isAbnormal": false,
            "isCritical": false,
            "observationStatus": "F",
            "observationDatetime": null,
            "performingOrg": null
          },
          {
            "rid": 701,
            "obxSequence": 2,
            "valueType": "NM",
            "observationCode": "2823-3",
            "observationName": "Potassium",
            "observationValue": "6.8",
            "units": "mmol/L",
            "referenceRange": "3.5-5.1",
            "abnormalFlag": "HH",
            "isAbnormal": true,
            "isCritical": true,
            "observationStatus": "F",
            "observationDatetime": null,
            "performingOrg": null
          }
        ]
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-results-rid"></a>
### Get a result with its observations

`GET /api/v1/emr/results/{rid}`

A LAB result needs LABORATORY_READ, a RAD result RADIOLOGY_READ. Another tenant's result is 404.

| | |
|---|---|
| Permission | `LABORATORY_READ` (LAB) or `RADIOLOGY_READ` (RAD), by the result's type |
| Success | `200 OK` — envelope → `data`: [ResultResponse](#resultresponse) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 500,
    "fhirId": "diagnosticreport-500",
    "encounterRid": 200,
    "patientRid": 1001,
    "patientMrn": "MRN-2026-00001",
    "orderRid": 400,
    "placerOrderNumber": "ORD-2026-001",
    "fillerOrderNumber": "LAB-55821",
    "resultType": "LAB",
    "serviceCode": "58410-2",
    "serviceName": "CBC",
    "resultStatus": "F",
    "resultDatetime": "2026-01-15T12:00:00Z",
    "reportDatetime": null,
    "performingLab": "CENTRAL-LAB",
    "interpretingProvider": null,
    "clinicalInfo": null,
    "hasCritical": true,
    "acknowledgedAt": null,
    "acknowledgedBy": null,
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T12:00:03Z",
    "updatedAt": null,
    "observations": [
      {
        "rid": 700,
        "obxSequence": 1,
        "valueType": "NM",
        "observationCode": "6690-2",
        "observationName": "WBC",
        "observationValue": "7.2",
        "units": "10*3/uL",
        "referenceRange": "4.5-11.0",
        "abnormalFlag": "N",
        "isAbnormal": false,
        "isCritical": false,
        "observationStatus": "F",
        "observationDatetime": null,
        "performingOrg": null
      },
      {
        "rid": 701,
        "obxSequence": 2,
        "valueType": "NM",
        "observationCode": "2823-3",
        "observationName": "Potassium",
        "observationValue": "6.8",
        "units": "mmol/L",
        "referenceRange": "3.5-5.1",
        "abnormalFlag": "HH",
        "isAbnormal": true,
        "isCritical": true,
        "observationStatus": "F",
        "observationDatetime": null,
        "performingOrg": null
      }
    ]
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


<a id="post-emr-results-rid-acknowledge"></a>
### Acknowledge a critical result

`POST /api/v1/emr/results/{rid}/acknowledge`

Addition to the API document. Records that a clinician has seen the critical value (acknowledgedAt, acknowledgedBy = caller); the result leaves GET /results/critical. Optional body { actionTaken } (at most 500 characters): what the clinician did about it, returned as acknowledgedActionTaken; a call without a body still works. A result without a critical value, or one already acknowledged, is 409 INVALID_STATUS_TRANSITION. Allowed after discharge (the result still needs acknowledging). A LAB result needs LABORATORY_READ + LABORATORY_APPROVE; a RAD result RADIOLOGY_READ + RADIOLOGY_UPDATE.

| | |
|---|---|
| Permission | LAB result: `LABORATORY_READ` + `LABORATORY_APPROVE`; RAD result: `RADIOLOGY_READ` + `RADIOLOGY_UPDATE` |
| Success | `200 OK` — envelope → `data`: [ResultResponse](#resultresponse) |
| Request body | [ResultAcknowledgeRequest](#resultacknowledgerequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "actionTaken": "Called the ward doctor; potassium repeated"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 500,
    "fhirId": "diagnosticreport-500",
    "encounterRid": 200,
    "patientRid": 1001,
    "patientMrn": "MRN-2026-00001",
    "orderRid": 400,
    "placerOrderNumber": "ORD-2026-001",
    "fillerOrderNumber": "LAB-55821",
    "resultType": "LAB",
    "serviceCode": "58410-2",
    "serviceName": "CBC",
    "resultStatus": "F",
    "resultDatetime": "2026-01-15T12:00:00Z",
    "reportDatetime": null,
    "performingLab": "CENTRAL-LAB",
    "interpretingProvider": null,
    "clinicalInfo": null,
    "hasCritical": true,
    "acknowledgedAt": "2026-01-15T12:04:10Z",
    "acknowledgedBy": "22222222-2222-4222-8222-222222222222",
    "acknowledgedActionTaken": "Called the ward doctor; potassium repeated",
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T12:00:03Z",
    "updatedAt": "2026-01-15T12:04:10Z",
    "observations": [
      {
        "rid": 700,
        "obxSequence": 1,
        "valueType": "NM",
        "observationCode": "6690-2",
        "observationName": "WBC",
        "observationValue": "7.2",
        "units": "10*3/uL",
        "referenceRange": "4.5-11.0",
        "abnormalFlag": "N",
        "isAbnormal": false,
        "isCritical": false,
        "observationStatus": "F",
        "observationDatetime": null,
        "performingOrg": null
      },
      {
        "rid": 701,
        "obxSequence": 2,
        "valueType": "NM",
        "observationCode": "2823-3",
        "observationName": "Potassium",
        "observationValue": "6.8",
        "units": "mmol/L",
        "referenceRange": "3.5-5.1",
        "abnormalFlag": "HH",
        "isAbnormal": true,
        "isCritical": true,
        "observationStatus": "F",
        "observationDatetime": null,
        "performingOrg": null
      }
    ]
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### ResultResponse

A result with its observations (emr.emr_oru_result + emr_oru_observation). fhirId is the FHIR DiagnosticReport id. acknowledgedAt / acknowledgedBy are set once a clinician has acknowledged a critical result; acknowledgedActionTaken is what they did about it (optional).

| Field | Type |
|---|---|
| `rid` | integer |
| `fhirId` | string |
| `encounterRid` | integer |
| `patientRid` | integer |
| `patientMrn` | string |
| `orderRid` | integer |
| `placerOrderNumber` | string |
| `fillerOrderNumber` | string |
| `resultType` | string |
| `serviceCode` | string |
| `serviceName` | string |
| `resultStatus` | string |
| `resultDatetime` | string (date-time, UTC) |
| `reportDatetime` | string (date-time, UTC) |
| `performingLab` | string |
| `interpretingProvider` | string |
| `clinicalInfo` | string |
| `hasCritical` | boolean |
| `acknowledgedAt` | string (date-time, UTC) |
| `acknowledgedBy` | string (uuid) |
| `acknowledgedActionTaken` | string |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |
| `observations` | [ObservationResponse](#observationresponse)[] |

### ResultCreateRequest

the result header and its OBX observations. resultType LAB needs LABORATORY_UPDATE, RAD needs RADIOLOGY_UPDATE. entrySource is ignored (MANUAL from the screens).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `encounterRid` | integer | **yes** |  |
| `patientRid` | integer | no |  |
| `orderRid` | integer | no | Optional: the order this result answers (same encounter and type, not cancelled). |
| `resultType` | string | **yes** | resultType must be LAB or RAD |
| `serviceCode` | string | no | length ≤ 50; Defaults to the order's serviceCode. |
| `serviceName` | string | no | length ≤ 200; Defaults to the order's serviceName. |
| `resultStatus` | string | **yes** | resultStatus must be P, F or C; HL7 table 0123: P preliminary, F final, C corrected. |
| `resultDatetime` | string (date-time, UTC) | no | Defaults to now; not in the future. |
| `reportDatetime` | string (date-time, UTC) | no |  |
| `fillerOrderNumber` | string | no | length ≤ 50 |
| `performingLab` | string | no | length ≤ 100 |
| `interpretingProvider` | string | no | length ≤ 50 |
| `clinicalInfo` | string | no | length ≤ 500 |
| `observations` | [ObservationRequest](#observationrequest)[] | **yes** | not empty; length ≤ 200 |

### ResultAcknowledgeRequest

Optional body of POST /results/{rid}/acknowledge (GAP-017): what the clinician did about the critical value (JCI traceability). A call without a body still acknowledges.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `actionTaken` | string | no | length ≤ 500 |

### ObservationResponse

One OBX row. isAbnormal: a flag other than N; isCritical: LL, HH or AA.

| Field | Type |
|---|---|
| `rid` | integer |
| `obxSequence` | integer |
| `valueType` | string |
| `observationCode` | string |
| `observationName` | string |
| `observationValue` | string |
| `units` | string |
| `referenceRange` | string |
| `abnormalFlag` | string |
| `isAbnormal` | boolean |
| `isCritical` | boolean |
| `observationStatus` | string |
| `observationDatetime` | string (date-time, UTC) |
| `performingOrg` | string |

### ObservationRequest

One OBX row of POST /api/v1/emr/results.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `obxSequence` | integer | **yes** | Positive |
| `valueType` | string | **yes** | valueType must be one of NM, ST, TX, FT, CE, CWE, SN, DT, TS; HL7 table 0125: NM numeric, ST string, TX / FT text, CE / CWE coded, SN structured numeric. |
| `observationCode` | string | **yes** | length ≤ 50 |
| `observationName` | string | **yes** | length ≤ 200 |
| `observationValue` | string | no |  |
| `units` | string | no | length ≤ 50 |
| `referenceRange` | string | no | length ≤ 100 |
| `abnormalFlag` | string | no | abnormalFlag must be one of N, L, H, LL, HH, A, AA; HL7 table 0078; LL, HH and AA are critical. |
| `observationStatus` | string | no | observationStatus must be one of P, F, C, X; HL7 table 0085 (P preliminary, F final, C corrected, X cannot be obtained); defaults to resultStatus. |
| `observationDatetime` | string (date-time, UTC) | no |  |
| `performingOrg` | string | no | length ≤ 100 |
