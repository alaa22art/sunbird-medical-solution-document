# EMR — Appointments

> API **v1.3** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Book, change and cancel appointments (HL7 SIU S12, S13, S14) and list today's appointments.

States: `SCHEDULED` → `MODIFIED` (after a change) → `CANCELLED`. A provider cannot have two overlapping appointments (409 `SLOT_TAKEN`; slots are `[start, end)`, so 10:00–10:30 and 10:30–11:00 do not clash). `durationMinutes` defaults to 30. **"Today" is the UTC day** (03:00–03:00 in Saudi time). Full rules: [integration guide §12](../integration-guide.md#12-orders-results-and-appointments-rules-the-screens-rely-on).

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/appointments`](#post-emr-appointments) | `APPOINTMENT_MGMT_CREATE` | Book an appointment (S12) |
| `PUT` | [`/api/v1/emr/appointments/{rid}`](#put-emr-appointments-rid) | `APPOINTMENT_MGMT_UPDATE` | Change an appointment (S13) |
| `PATCH` | [`/api/v1/emr/appointments/{rid}/cancel`](#patch-emr-appointments-rid-cancel) | `APPOINTMENT_MGMT_DELETE` | Cancel an appointment (S14) |
| `GET` | [`/api/v1/emr/appointments/today`](#get-emr-appointments-today) | `APPOINTMENT_MGMT_READ` | Today's appointments |

## Details

<a id="post-emr-appointments"></a>
### Book an appointment (S12)

`POST /api/v1/emr/appointments`

For a living patient of the tenant; encounterRid (optional) must be that patient's. placerAppointmentId is unique per tenant (409 APPOINTMENT_ID_EXISTS). startDatetime cannot be in the past; durationMinutes defaults to 30 (endDatetime = start + duration). A provider has one appointment at a time: an overlapping one is 409 SLOT_TAKEN. Starts SCHEDULED and queues the 'appointment booked' notification. appointmentType defaults to ROUTINE.

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [AppointmentResponse](#appointmentresponse) |
| Request body | [AppointmentCreateRequest](#appointmentcreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 1001,
  "placerAppointmentId": "APT-2026-001",
  "appointmentType": "ROUTINE",
  "appointmentReason": "Follow-up",
  "startDatetime": "2026-01-20T10:00:00Z",
  "durationMinutes": 30,
  "clinicCode": "CLINIC-OPD-01",
  "providerId": "DR002"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 600,
    "fhirId": "appointment-600",
    "patientRid": 1001,
    "patientMrn": "MRN-2026-00001",
    "encounterRid": null,
    "placerAppointmentId": "APT-2026-001",
    "fillerAppointmentId": null,
    "appointmentStatus": "SCHEDULED",
    "appointmentType": "ROUTINE",
    "appointmentReason": "Follow-up",
    "startDatetime": "2026-01-20T10:00:00Z",
    "endDatetime": "2026-01-20T10:30:00Z",
    "durationMinutes": 30,
    "clinicCode": "CLINIC-OPD-01",
    "resourceId": null,
    "providerId": "DR002",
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
| 409 | `APPOINTMENT_ID_EXISTS` | show under the appointment id field |
| 409 | `SLOT_TAKEN` | show the clash; offer another time or provider |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="put-emr-appointments-rid"></a>
### Change an appointment (S13)

`PUT /api/v1/emr/appointments/{rid}`

Partial: only the fields sent change. version is required (409 VERSION_CONFLICT when stale). Only a SCHEDULED or MODIFIED appointment (else 409 INVALID_STATUS_TRANSITION); it becomes MODIFIED, as the API document says. A new time cannot be in the past and must not clash with the provider's other appointments (409 SLOT_TAKEN).

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [AppointmentResponse](#appointmentresponse) |
| Request body | [AppointmentUpdateRequest](#appointmentupdaterequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 0,
  "startDatetime": "2026-01-21T11:00:00Z",
  "clinicCode": "CLINIC-OPD-02"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 600,
    "fhirId": "appointment-600",
    "patientRid": 1001,
    "patientMrn": "MRN-2026-00001",
    "encounterRid": null,
    "placerAppointmentId": "APT-2026-001",
    "fillerAppointmentId": null,
    "appointmentStatus": "MODIFIED",
    "appointmentType": "ROUTINE",
    "appointmentReason": "Follow-up",
    "startDatetime": "2026-01-21T11:00:00Z",
    "endDatetime": "2026-01-21T11:30:00Z",
    "durationMinutes": 30,
    "clinicCode": "CLINIC-OPD-02",
    "resourceId": null,
    "providerId": "DR002",
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": "2026-01-16T08:00:00Z"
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
| 409 | `SLOT_TAKEN` | show the clash; offer another time or provider |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-emr-appointments-rid-cancel"></a>
### Cancel an appointment (S14)

`PATCH /api/v1/emr/appointments/{rid}/cancel`

Only a SCHEDULED or MODIFIED appointment (else 409 INVALID_STATUS_TRANSITION). cancelReason is required and stored in the appointment log. Frees the provider's slot and queues the 'appointment cancelled' notification. version optional (send it).

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_DELETE` |
| Success | `200 OK` — envelope → `data`: [AppointmentResponse](#appointmentresponse) |
| Request body | [CancelRequest](#cancelrequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "cancelReason": "Patient request",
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
    "rid": 600,
    "fhirId": "appointment-600",
    "patientRid": 1001,
    "patientMrn": "MRN-2026-00001",
    "encounterRid": null,
    "placerAppointmentId": "APT-2026-001",
    "fillerAppointmentId": null,
    "appointmentStatus": "CANCELLED",
    "appointmentType": "ROUTINE",
    "appointmentReason": "Follow-up",
    "startDatetime": "2026-01-20T10:00:00Z",
    "endDatetime": "2026-01-20T10:30:00Z",
    "durationMinutes": 30,
    "clinicCode": "CLINIC-OPD-01",
    "resourceId": null,
    "providerId": "DR002",
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": "2026-01-16T08:00:00Z"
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


<a id="get-emr-appointments-today"></a>
### Today's appointments

`GET /api/v1/emr/appointments/today`

Appointments starting today, where today is the UTC day (as for the dashboard), in start order (a schedule, not newest first), all statuses unless status is given. Optional clinicCode, providerId and status filters. Paged (the API document shows a plain array): page is 0-based, size 1-100 (default 20).

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: paged [AppointmentResponse](#appointmentresponse) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `clinicCode` | string | no | e.g. CLINIC-OPD-01 |
| `providerId` | string | no | e.g. DR002 |
| `status` | string | no | SCHEDULED, MODIFIED, CANCELLED, NOSHOW, COMPLETED |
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
        "rid": 600,
        "fhirId": "appointment-600",
        "patientRid": 1001,
        "patientMrn": "MRN-2026-00001",
        "encounterRid": null,
        "placerAppointmentId": "APT-2026-001",
        "fillerAppointmentId": null,
        "appointmentStatus": "SCHEDULED",
        "appointmentType": "ROUTINE",
        "appointmentReason": "Follow-up",
        "startDatetime": "2026-01-20T10:00:00Z",
        "endDatetime": "2026-01-20T10:30:00Z",
        "durationMinutes": 30,
        "clinicCode": "CLINIC-OPD-01",
        "resourceId": null,
        "providerId": "DR002",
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### AppointmentResponse

One appointment (emr.emr_sch_appointment). fhirId is the FHIR Appointment id.

| Field | Type |
|---|---|
| `rid` | integer |
| `fhirId` | string |
| `patientRid` | integer |
| `patientMrn` | string |
| `encounterRid` | integer |
| `placerAppointmentId` | string |
| `fillerAppointmentId` | string |
| `appointmentStatus` | string |
| `appointmentType` | string |
| `appointmentReason` | string |
| `startDatetime` | string (date-time, UTC) |
| `endDatetime` | string (date-time, UTC) |
| `durationMinutes` | integer |
| `clinicCode` | string |
| `resourceId` | string |
| `providerId` | string |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |

### AppointmentCreateRequest

entrySource is ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | **yes** |  |
| `encounterRid` | integer | no | Optional: an encounter of the same patient. |
| `placerAppointmentId` | string | **yes** | length ≤ 50 |
| `appointmentType` | string | no | length ≤ 50 |
| `appointmentReason` | string | no | length ≤ 200 |
| `startDatetime` | string (date-time, UTC) | **yes** | Not in the past. |
| `durationMinutes` | integer | no | Positive; ≤ 1440; Default 30. |
| `clinicCode` | string | no | length ≤ 20 |
| `resourceId` | string | no | length ≤ 50 |
| `providerId` | string | no | length ≤ 50; The provider booked; one appointment per provider at a time (409 SLOT_TAKEN). |

### AppointmentUpdateRequest

HL7 S13: partial, only the fields sent change. version is required. updatedBy (API document) is ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `version` | integer | **yes** |  |
| `startDatetime` | string (date-time, UTC) | no |  |
| `durationMinutes` | integer | no | Positive; ≤ 1440 |
| `clinicCode` | string | no | length ≤ 20 |
| `resourceId` | string | no | length ≤ 50 |
| `providerId` | string | no | length ≤ 50 |
| `appointmentType` | string | no | length ≤ 50 |
| `appointmentReason` | string | no | length ≤ 200 |

### CancelRequest

and /appointments/{rid}/cancel. updatedBy (API document) is ignored: the caller is taken from the cookie. version is optional (the API document has none); the screens should send it.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `cancelReason` | string | **yes** | length ≤ 200 |
| `version` | integer | no |  |
