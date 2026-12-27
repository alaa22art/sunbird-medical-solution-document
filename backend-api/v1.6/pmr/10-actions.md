# PMR — Action-bar writes

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

The action bar: place an order, record vitals, add a diagnosis, book an appointment, transfer and discharge. Each one checks the same rules as the banner's `availableActions` and then writes through the EMR service, so EMR rules and EMR errors apply unchanged.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/pmr/encounters/{encounterRid}/orders`](#post-pmr-encounters-encounterrid-orders) | `LABORATORY_CREATE` or `RADIOLOGY_CREATE` | New order (lab or radiology) |
| `POST` | [`/api/v1/pmr/encounters/{encounterRid}/vitals`](#post-pmr-encounters-encounterrid-vitals) | `VITALS_CREATE` | Record vitals |
| `POST` | [`/api/v1/pmr/encounters/{encounterRid}/diagnoses`](#post-pmr-encounters-encounterrid-diagnoses) | `DIAGNOSIS_CREATE` | Add diagnosis (ICD-10) |
| `POST` | [`/api/v1/pmr/patients/{patientRid}/appointments`](#post-pmr-patients-patientrid-appointments) | `APPOINTMENT_MGMT_CREATE` | Book appointment |
| `POST` | [`/api/v1/pmr/encounters/{encounterRid}/transfer`](#post-pmr-encounters-encounterrid-transfer) | `ADT_MGMT_UPDATE` | Transfer to another ward or bed |
| `POST` | [`/api/v1/pmr/encounters/{encounterRid}/discharge`](#post-pmr-encounters-encounterrid-discharge) | `ADT_MGMT_UPDATE` | Discharge; closes the encounter (becomes read-only) |

## Details

<a id="post-pmr-encounters-encounterrid-orders"></a>
### New order (lab or radiology)

`POST /api/v1/pmr/encounters/{encounterRid}/orders`

NEW_ORDER. category lab needs LABORATORY_CREATE, rad RADIOLOGY_CREATE (403 otherwise, even with the other code). code: LOINC (lab) or the procedure code (rad), max 50; name: its display, max 200 (plain text until the order catalogue). priority routine | urgent | stat (HL7 0027 R / A / S); note (max 500) is the clinical information. The order number is generated (PMR-…); the ordering provider is the caller. 201 with data.rid (the order).

| | |
|---|---|
| Permission | `LABORATORY_CREATE` **or** `RADIOLOGY_CREATE` (any one) |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [CreateOrderRequest](#createorderrequest) |
| Path | `encounterRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 4021,
  "category": "lab",
  "code": "58410-2",
  "name": "Complete blood count",
  "priority": "urgent",
  "note": "Fever 39.1 since last night"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 912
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
| 409 | `ORDER_NUMBER_EXISTS` | show under the order number field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-pmr-encounters-encounterrid-vitals"></a>
### Record vitals

`POST /api/v1/pmr/encounters/{encounterRid}/vitals`

RECORD_VITALS. The readings taken at `at` (not in the future): hr, bpSys, bpDia, rr, spo2 (0–100), tempC; at least one. Each value becomes one EMR vital (LOINC 8867-4, 8480-6, 8462-4, 9279-1, 59408-5, 8310-5), all in one transaction. 201 with data { rids, point (as on the Vitals tab), flags (HL7 0078 flag per value, computed by the EMR), critical }.

| | |
|---|---|
| Permission | `VITALS_CREATE` |
| Success | `201 Created` — envelope → `data`: [VitalsRecorded](#vitalsrecorded) |
| Request body | [RecordVitalsRequest](#recordvitalsrequest) |
| Path | `encounterRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 4021,
  "at": "2026-01-15T09:30:00+03:00",
  "hr": 112,
  "bpSys": 98,
  "bpDia": 61,
  "rr": 22,
  "spo2": 93,
  "tempC": 38.6
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rids": [
      9001,
      9002,
      9003,
      9004,
      9005,
      9006
    ],
    "point": {
      "at": "2026-01-15T06:30:00Z",
      "encounterRid": 83,
      "hr": 112,
      "bpSys": 98,
      "bpDia": 61,
      "rr": 22,
      "spo2": 93,
      "tempC": 38.6
    },
    "flags": {
      "hr": "H",
      "bpSys": "N",
      "bpDia": "N",
      "rr": "H",
      "spo2": "L",
      "tempC": "H"
    },
    "critical": false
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


<a id="post-pmr-encounters-encounterrid-diagnoses"></a>
### Add diagnosis (ICD-10)

`POST /api/v1/pmr/encounters/{encounterRid}/diagnoses`

ADD_DIAGNOSIS. code: ICD-10 (E11, J18.9), display { en (required), ar }; primary true → PRIMARY (a second active PRIMARY on the encounter is 409 CONFLICT), else SECONDARY; onsetDate optional (not in the future). The caller is recorded as the diagnosing clinician. 201 with data.rid.

| | |
|---|---|
| Permission | `DIAGNOSIS_CREATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [AddDiagnosisRequest](#adddiagnosisrequest) |
| Path | `encounterRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 4021,
  "code": "J18.9",
  "display": {
    "en": "Pneumonia, unspecified organism",
    "ar": "التهاب رئوي، كائن حي غير محدد"
  },
  "primary": true
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 377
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


<a id="post-pmr-patients-patientrid-appointments"></a>
### Book appointment

`POST /api/v1/pmr/patients/{patientRid}/appointments`

BOOK_APPOINTMENT, judged on the encounter the banner shows (encounterRid, else the latest open, else the latest; a patient without encounters may book): a closed latest encounter is 409 ENCOUNTER_CLOSED, a deceased patient 409 PATIENT_DECEASED, no APPOINTMENT_MGMT_CREATE 403. start (not in the past), clinic (clinic code, max 20), provider: the user id of an active DOCTOR / NURSE of the tenant from GET /pmr/practitioners (else 422), reason (max 200), durationMinutes (default 30). The same provider at the same time is 409 SLOT_TAKEN. 201 with data.rid. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [BookAppointmentRequest](#bookappointmentrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "start": "2026-01-22T10:00:00+03:00",
  "clinic": "CARD",
  "provider": "3f1c9a52-7d4e-4b8a-9c21-5e6f7a8b9c0d",
  "reason": "Follow-up after discharge",
  "durationMinutes": 30,
  "encounterRid": 83
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 1204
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
| 409 | `SLOT_TAKEN` | show the clash; offer another time or provider |
| 409 | `APPOINTMENT_ID_EXISTS` | show under the appointment id field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-pmr-encounters-encounterrid-transfer"></a>
### Transfer to another ward or bed

`POST /api/v1/pmr/encounters/{encounterRid}/transfer`

TRANSFER (EMR ADT A02), only while the encounter has an active admission (409 NOT_ADMITTED). toWard and toBed required, toRoom optional (free text, max 20, until the location catalogue); reason max 200. toBranchId, when sent, must be the encounter's branch: a transfer to another branch is not possible yet (422, field toBranchId). 201 with data.rid (the transfer).

| | |
|---|---|
| Permission | `ADT_MGMT_UPDATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [TransferPatientRequest](#transferpatientrequest) |
| Path | `encounterRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 4021,
  "toWard": "W3",
  "toRoom": "312",
  "toBed": "B",
  "reason": "Step-down from ICU"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 58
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


<a id="post-pmr-encounters-encounterrid-discharge"></a>
### Discharge; closes the encounter (becomes read-only)

`POST /api/v1/pmr/encounters/{encounterRid}/discharge`

DISCHARGE (EMR ADT A03), only while the encounter has an active admission (409 NOT_ADMITTED). disposition home | transfer-out | against-advice | expired | other, stored as HL7 0112 01 / 02 / 07 / 20; other has no code and needs the note (422). expired records the patient as deceased. at: not in the future, not before the admission. note max 500. The encounter becomes FINISHED: afterwards the banner offers only LATE_ENTRY. 201 with data.rid (the discharge).

| | |
|---|---|
| Permission | `ADT_MGMT_UPDATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [DischargePatientRequest](#dischargepatientrequest) |
| Path | `encounterRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "patientRid": 4021,
  "disposition": "home",
  "at": "2026-01-18T11:00:00+03:00",
  "note": "Discharged with oral antibiotics for 7 days"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 41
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


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### Created

data of a PMR create: the new record's rid.

| Field | Type |
|---|---|
| `rid` | integer |

### CreateOrderRequest

code is the LOINC code (lab) or the procedure code (rad) and name its display, both plain text until the order catalogue (sprint 10, GAP-015). priority: routine | urgent | stat (HL7 0027 R / A / S).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | no |  |
| `category` | $", message = "category must be lab or rad") String | no |  |
| `code` | string | no |  |
| `name` | string | no |  |
| `priority` | $", message = "priority must be routine, urgent or stat")
        String | no |  |
| `note` | string | no |  |

### VitalsRecorded

Answer of POST /pmr/encounters/{encounterRid}/vitals: the rids of the EMR vitals written (one per value), the point as the Vitals tab shows it, the HL7 table 0078 flag of each value (N, L, H, LL, HH; keys hr, bpSys, bpDia, rr, spo2, tempC) as the EMR computed it, and whether one of them is critical.

| Field | Type |
|---|---|
| `rids` | integer[] |
| `point` | [VitalsPoint](#vitalspoint) |
| `flags` | Map<String, String> |
| `critical` | boolean |

### RecordVitalsRequest

the readings taken at {@code at}; each value sent becomes one EMR vital (LOINC 8867-4, 8480-6, 8462-4, 9279-1, 59408-5, 8310-5). At least one.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | no |  |
| `at` | string (date-time) | no |  |
| `hr` | integer | no |  |
| `bpSys` | integer | no |  |
| `bpDia` | integer | no |  |
| `rr` | integer | no |  |
| `spo2` | integer | no |  |
| `tempC` | number | no |  |

### AddDiagnosisRequest

ICD-10 code with its display { en, ar }; primary true → type PRIMARY (one active PRIMARY per encounter, EMR rule), else SECONDARY.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | no |  |
| `code` | string | no |  |
| `display` | [Display](#display) | no |  |
| `primary` | boolean | no |  |
| `onsetDate` | string (date, yyyy-MM-dd) | no |  |

### BookAppointmentRequest

provider is the user id of a practitioner of the tenant (GET /pmr/practitioners); clinic is the clinic code (free text until the location catalogue); durationMinutes defaults to 30; encounterRid optionally links the encounter shown in the banner.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `start` | string (date-time) | no |  |
| `clinic` | string | no |  |
| `provider` | string | no |  |
| `reason` | string | no |  |
| `durationMinutes` | integer | no |  |
| `encounterRid` | integer | no |  |

### TransferPatientRequest

Ward, room and bed are free text until the location catalogue (sprint 10, GAP-016). toBranchId, when sent, must be the encounter's branch: a transfer to another branch is not allowed yet (422).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | no |  |
| `toBranchId` | string (uuid) | no |  |
| `toWard` | string | no |  |
| `toRoom` | string | no |  |
| `toBed` | string | no |  |
| `reason` | string | no |  |

### DischargePatientRequest

disposition is stored as HL7 v2 table 0112: home 01, transfer-out 02, against-advice 07, expired 20 (records the patient as deceased); other has no code and needs the note.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `patientRid` | integer | no |  |
| `disposition` | $",
                message = "disposition must be home, transfer-out, against-advice, expired or other")
        String | no |  |
| `at` | string (date-time) | no |  |
| `note` | string | no |  |

### VitalsPoint

Vital signs at one time; missing ones are left out. encounterRid is set on the points of the Vitals tab series (the encounter of the readings), not on latest values.

| Field | Type |
|---|---|
| `at` | string (date-time, UTC) |
| `hr` | integer |
| `bpSys` | integer |
| `bpDia` | integer |
| `rr` | integer |
| `spo2` | integer |
| `tempC` | number |
| `encounterRid` | integer |

### Display

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
