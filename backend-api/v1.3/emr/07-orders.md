# EMR — Orders (lab and radiology)

> API **v1.3** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Place lab (LAB) and radiology (RAD) orders for an encounter, cancel them, and list an encounter's orders (HL7 ORM).

**The order's type decides the permission:** `LAB` needs `LABORATORY_*`, `RAD` needs `RADIOLOGY_*`. States: `ORDERED` → `IN_PROGRESS` (preliminary result) → `COMPLETED` (final result); cancel only while `ORDERED`. Full rules: [integration guide §12](../integration-guide.md#12-orders-results-and-appointments-rules-the-screens-rely-on).

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/orders`](#post-emr-orders) | `LABORATORY_CREATE` for a LAB order, `RADIOLOGY_CREATE` for a RAD order | Place an order (NW) |
| `PATCH` | [`/api/v1/emr/orders/{rid}/cancel`](#patch-emr-orders-rid-cancel) | `LABORATORY_DELETE` (LAB) or `RADIOLOGY_DELETE` (RAD), by the order's type | Cancel an order (CA) |
| `GET` | [`/api/v1/emr/orders/encounter/{rid}`](#get-emr-orders-encounter-rid) | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read | List an encounter's orders |

## Details

<a id="post-emr-orders"></a>
### Place an order (NW)

`POST /api/v1/emr/orders`

orderType LAB needs LABORATORY_CREATE, RAD needs RADIOLOGY_CREATE (403 otherwise). serviceCode is the LOINC code of the test or study. placerOrderNumber is unique per tenant (409 ORDER_NUMBER_EXISTS). priority S/A/R/P/T (default R). orderedDatetime defaults to now and cannot be in the future. The encounter must be open and the patient living. Starts ORDERED; fhirId is the FHIR ServiceRequest id.

| | |
|---|---|
| Permission | `LABORATORY_CREATE` for a LAB order, `RADIOLOGY_CREATE` for a RAD order |
| Success | `201 Created` — envelope → `data`: [OrderResponse](#orderresponse) |
| Request body | [OrderCreateRequest](#ordercreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 200,
  "patientRid": 1001,
  "placerOrderNumber": "ORD-2026-001",
  "orderType": "LAB",
  "serviceCode": "58410-2",
  "serviceName": "CBC",
  "priority": "R",
  "orderedDatetime": "2026-01-15T10:00:00Z",
  "orderingProviderId": "DR001",
  "departmentCode": "LAB",
  "clinicalInfo": "Fever for 3 days",
  "specimenType": "BLD"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 400,
    "fhirId": "servicerequest-400",
    "encounterRid": 200,
    "patientRid": 1001,
    "placerOrderNumber": "ORD-2026-001",
    "fillerOrderNumber": null,
    "orderType": "LAB",
    "orderControl": "NW",
    "orderStatus": "ORDERED",
    "serviceCode": "58410-2",
    "serviceName": "CBC",
    "priority": "R",
    "orderedDatetime": "2026-01-15T10:00:00Z",
    "collectionDatetime": null,
    "orderingProviderId": "DR001",
    "departmentCode": "LAB",
    "clinicalInfo": "Fever for 3 days",
    "specimenType": "BLD",
    "bodySite": null,
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T10:00:02Z",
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
| 409 | `ORDER_NUMBER_EXISTS` | show under the order number field |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-emr-orders-rid-cancel"></a>
### Cancel an order (CA)

`PATCH /api/v1/emr/orders/{rid}/cancel`

Only while ORDERED, i.e. before any result (else 409 INVALID_STATUS_TRANSITION). A LAB order needs LABORATORY_DELETE, a RAD order RADIOLOGY_DELETE. cancelReason is required and written to the order log. Send version from the last read (optional; stale is 409 VERSION_CONFLICT).

| | |
|---|---|
| Permission | `LABORATORY_DELETE` (LAB) or `RADIOLOGY_DELETE` (RAD), by the order's type |
| Success | `200 OK` — envelope → `data`: [OrderResponse](#orderresponse) |
| Request body | [CancelRequest](#cancelrequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "cancelReason": "Duplicate order",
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
    "rid": 400,
    "fhirId": "servicerequest-400",
    "encounterRid": 200,
    "patientRid": 1001,
    "placerOrderNumber": "ORD-2026-001",
    "fillerOrderNumber": null,
    "orderType": "LAB",
    "orderControl": "CA",
    "orderStatus": "CANCELLED",
    "serviceCode": "58410-2",
    "serviceName": "CBC",
    "priority": "R",
    "orderedDatetime": "2026-01-15T10:00:00Z",
    "collectionDatetime": null,
    "orderingProviderId": "DR001",
    "departmentCode": "LAB",
    "clinicalInfo": "Fever for 3 days",
    "specimenType": "BLD",
    "bodySite": null,
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T10:00:02Z",
    "updatedAt": "2026-01-15T10:30:00Z"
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
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-orders-encounter-rid"></a>
### List an encounter's orders

`GET /api/v1/emr/orders/encounter/{rid}`

Newest first, all statuses. Only the categories the caller may read: LAB with LABORATORY_READ, RAD with RADIOLOGY_READ. Paged (the API document shows a plain array): page is 0-based, size 1-100 (default 20).

| | |
|---|---|
| Permission | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read |
| Success | `200 OK` — envelope → `data`: paged [OrderResponse](#orderresponse) |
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
        "rid": 400,
        "fhirId": "servicerequest-400",
        "encounterRid": 200,
        "patientRid": 1001,
        "placerOrderNumber": "ORD-2026-001",
        "fillerOrderNumber": null,
        "orderType": "LAB",
        "orderControl": "NW",
        "orderStatus": "ORDERED",
        "serviceCode": "58410-2",
        "serviceName": "CBC",
        "priority": "R",
        "orderedDatetime": "2026-01-15T10:00:00Z",
        "collectionDatetime": null,
        "orderingProviderId": "DR001",
        "departmentCode": "LAB",
        "clinicalInfo": "Fever for 3 days",
        "specimenType": "BLD",
        "bodySite": null,
        "entrySource": "MANUAL",
        "version": 0,
        "createdAt": "2026-01-15T10:00:02Z",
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


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### OrderResponse

One order (emr.emr_orm_order). fhirId is the FHIR ServiceRequest id.

| Field | Type |
|---|---|
| `rid` | integer |
| `fhirId` | string |
| `encounterRid` | integer |
| `patientRid` | integer |
| `placerOrderNumber` | string |
| `fillerOrderNumber` | string |
| `orderType` | string |
| `orderControl` | string |
| `orderStatus` | string |
| `serviceCode` | string |
| `serviceName` | string |
| `priority` | string |
| `orderedDatetime` | string (date-time, UTC) |
| `collectionDatetime` | string (date-time, UTC) |
| `orderingProviderId` | string |
| `departmentCode` | string |
| `clinicalInfo` | string |
| `specimenType` | string |
| `bodySite` | string |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |

### OrderCreateRequest

orderType LAB or RAD decides the permission (LABORATORY_CREATE / RADIOLOGY_CREATE). orderControl and entrySource are ignored (NW, MANUAL).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `encounterRid` | integer | **yes** |  |
| `patientRid` | integer | no | Optional; when sent it must be the encounter's patient (422). |
| `placerOrderNumber` | string | **yes** | length ≤ 50 |
| `orderType` | string | **yes** | orderType must be LAB or RAD |
| `serviceCode` | string | **yes** | length ≤ 50 |
| `serviceName` | string | **yes** | length ≤ 200 |
| `priority` | string | no | priority must be one of S, A, R, P, T; HL7 table 0027: S stat, A ASAP, R routine (default), P pre-op, T timing critical. |
| `orderedDatetime` | string (date-time, UTC) | no | Defaults to now; not in the future. |
| `orderingProviderId` | string | no | length ≤ 50 |
| `departmentCode` | string | no | length ≤ 20 |
| `clinicalInfo` | string | no | length ≤ 500 |
| `specimenType` | string | no | length ≤ 50 |
| `bodySite` | string | no | length ≤ 100 |

### CancelRequest

and /appointments/{rid}/cancel. updatedBy (API document) is ignored: the caller is taken from the cookie. version is optional (the API document has none); the screens should send it.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `cancelReason` | string | **yes** | length ≤ 200 |
| `version` | integer | no |  |
