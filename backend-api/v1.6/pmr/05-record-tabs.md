# PMR — Record tabs (summary, visits, results, orders)

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Summary (with NEWS2, readmission / ED-return flags, active diagnoses), Visits, Results (with per-user unread and "mark as seen"), Orders.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/patients/{patientRid}/summary`](#get-pmr-patients-patientrid-summary) | `PMR_READ` | Summary tab: current encounter, visit history, safety, orders and results, vitals, NEWS2, active diagnoses |
| `GET` | [`/api/v1/pmr/patients/{patientRid}/visits`](#get-pmr-patients-patientrid-visits) | `PMR_READ` | Visits tab: the patient's encounters, newest first |
| `GET` | [`/api/v1/pmr/patients/{patientRid}/results`](#get-pmr-patients-patientrid-results) | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read | Results tab: lab and radiology result lines, critical and abnormal first |
| `POST` | [`/api/v1/pmr/patients/{patientRid}/results/seen`](#post-pmr-patients-patientrid-results-seen) | `LABORATORY_READ` or `RADIOLOGY_READ` (marks the types you may read) | Mark the patient's results as reviewed by the caller |
| `GET` | [`/api/v1/pmr/patients/{patientRid}/orders`](#get-pmr-patients-patientrid-orders) | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read | Orders tab: lab and radiology orders across encounters, newest first |

## Details

<a id="get-pmr-patients-patientrid-summary"></a>
### Summary tab: current encounter, visit history, safety, orders and results, vitals, NEWS2, active diagnoses

`GET /api/v1/pmr/patients/{patientRid}/summary`

currentEncounter: encounterRid, else the latest open encounter, else the latest (cancelled encounters are not shown); losDays in calendar days; attendingDisplay; diagnosis = the ACTIVE PRIMARY diagnosis, else the first recorded. visitHistory: encounters of the last 12 months by class (IP, OP, ED, DC, PA), lastVisit, readmission30d (this inpatient stay started at most 30 days after a previous inpatient discharge of the patient, any branch; readmissionOf = that encounter) and edReturn72h (this emergency visit started at most 72 hours after a previous emergency visit that ended without admission; edReturnOf). safety.criticalUnacknowledged: this patient's critical observations (HH, LL, AA) not acknowledged yet. ordersResults: the 5 newest result lines, newAbnormal (abnormal lines the caller has not seen), pendingLab / pendingRad (orders ORDERED or IN_PROGRESS; left out for a type the caller may not read); safety and ordersResults are left out when the caller may read no result type. latestVitals: latest value of each vital of the current encounter. earlyWarning: NEWS2 (RCP 2017, SpO2 scale 1) from the latest reading of each parameter of the current encounter in the last 24 hours; score and band null with insufficientData = the missing LOINC codes when a required parameter has no reading (never estimated). activeDiagnoses: every ACTIVE diagnosis of the patient across encounters, newest first. Another tenant's patient, or an encounterRid of another patient, is 404.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [PanelSummary](#panelsummary) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `encounterRid` | integer | no | Encounter shown; default the latest open encounter |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "currentEncounter": {
      "encounterRid": 1042,
      "patientClass": "IP",
      "state": "OPEN",
      "status": "IN_PROGRESS",
      "admittedAt": "2026-12-20T08:15:00Z",
      "losDays": 3,
      "location": "OLY · W3 12-B",
      "attending": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
      "attendingDisplay": {
        "en": "Khalid Al-Harbi",
        "ar": "خالد الحربي"
      },
      "diagnosis": {
        "rid": 311,
        "code": "J18.9",
        "system": "http://hl7.org/fhir/sid/icd-10",
        "display": {
          "en": "Pneumonia, unspecified organism",
          "ar": "التهاب رئوي، كائن غير محدد"
        },
        "status": "active",
        "encounterRid": 1042,
        "recordedAt": "2026-12-20T09:02:00Z"
      }
    },
    "visitHistory": {
      "periodMonths": 12,
      "total": 3,
      "byClass": {
        "IP": 2,
        "OP": 0,
        "ED": 1,
        "DC": 0,
        "PA": 0
      },
      "lastVisit": {
        "encounterRid": 1001,
        "class": "IP",
        "date": "2026-11-28"
      },
      "readmission30d": true,
      "readmissionOf": 1001,
      "edReturn72h": false
    },
    "safety": {
      "criticalUnacknowledged": [
        {
          "resultRid": 5521,
          "observationRid": 90211,
          "encounterRid": 1042,
          "test": "Potassium [Moles/volume] in Serum or Plasma",
          "value": "6.8",
          "unit": "mmol/L",
          "flag": "HH",
          "at": "2026-12-22T06:40:00Z"
        }
      ]
    },
    "ordersResults": {
      "pendingLab": 1,
      "pendingRad": 1,
      "newAbnormal": 2,
      "latest": [
        {
          "resultRid": 5521,
          "observationRid": 90211,
          "encounterRid": 1042,
          "test": "Potassium [Moles/volume] in Serum or Plasma",
          "value": "6.8",
          "unit": "mmol/L",
          "flag": "HH",
          "status": "final",
          "category": "lab",
          "at": "2026-12-22T06:40:00Z",
          "acknowledged": false,
          "unread": true
        }
      ]
    },
    "latestVitals": {
      "at": "2026-12-23T06:00:00Z",
      "hr": 104,
      "bpSys": 108,
      "bpDia": 66,
      "rr": 22,
      "spo2": 94,
      "tempC": 38.4
    },
    "earlyWarning": {
      "score": 8,
      "band": "high",
      "calculatedAt": "2026-12-23T06:00:00Z",
      "parameters": [
        {
          "code": "9279-1",
          "points": 2,
          "at": "2026-12-23T06:00:00Z"
        },
        {
          "code": "59408-5",
          "points": 1,
          "at": "2026-12-23T06:00:00Z"
        },
        {
          "code": "3151-8",
          "points": 2,
          "at": "2026-12-23T05:45:00Z"
        },
        {
          "code": "8480-6",
          "points": 1,
          "at": "2026-12-23T06:00:00Z"
        },
        {
          "code": "8867-4",
          "points": 1,
          "at": "2026-12-23T06:00:00Z"
        },
        {
          "code": "8310-5",
          "points": 1,
          "at": "2026-12-23T06:00:00Z"
        }
      ],
      "insufficientData": []
    },
    "activeDiagnoses": [
      {
        "rid": 311,
        "code": "J18.9",
        "system": "http://hl7.org/fhir/sid/icd-10",
        "display": {
          "en": "Pneumonia, unspecified organism",
          "ar": "التهاب رئوي، كائن غير محدد"
        },
        "status": "active",
        "encounterRid": 1042,
        "recordedAt": "2026-12-20T09:02:00Z"
      },
      {
        "rid": 288,
        "code": "E11.9",
        "system": "http://hl7.org/fhir/sid/icd-10",
        "display": {
          "en": "Type 2 diabetes mellitus without complications",
          "ar": "داء السكري من النوع 2 بدون مضاعفات"
        },
        "status": "active",
        "encounterRid": 1001,
        "recordedAt": "2026-11-28T10:20:00Z"
      }
    ]
  },
  "timestamp": "2026-12-23T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


<a id="get-pmr-patients-patientrid-visits"></a>
### Visits tab: the patient's encounters, newest first

`GET /api/v1/pmr/patients/{patientRid}/visits`

Every encounter of the patient in the tenant, all branches, newest first by start time; cancelled encounters are left out. patientClass filters by the UI class (IP, OP, ED, DC, PA; DC = day case); from = start date (UTC) from. Each visit: branch plate code, class, state (OPEN / CLOSED), start, end (null while open), location, attending + attendingDisplay, mainDiagnosis (the ACTIVE PRIMARY, else the first recorded) and disposition { en, ar } (HL7 table 0112) once discharged. Paged: size 1-100, default 50. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: paged [Visit](#visit) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `patientClass` | string | no | IP, OP, ED, DC or PA |
| `page` | integer | no | 0-based page |
| `size` | integer | no | Page size, 1-100, default 50 |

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
        "encounterRid": 1042,
        "patientClass": "IP",
        "state": "OPEN",
        "start": "2026-12-20T08:15:00Z",
        "end": null,
        "branchPlateCode": "OLY",
        "location": "W3 12-B",
        "attending": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
        "attendingDisplay": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
        },
        "mainDiagnosis": {
          "rid": 311,
          "code": "J18.9",
          "system": "http://hl7.org/fhir/sid/icd-10",
          "display": {
            "en": "Pneumonia, unspecified organism",
            "ar": "التهاب رئوي، كائن غير محدد"
          },
          "status": "active",
          "encounterRid": 1042,
          "recordedAt": "2026-12-20T09:02:00Z"
        }
      },
      {
        "encounterRid": 987,
        "patientClass": "DC",
        "state": "CLOSED",
        "start": "2026-11-02T07:30:00Z",
        "end": "2026-11-02T15:10:00Z",
        "branchPlateCode": "OLY",
        "attending": "DR001",
        "attendingDisplay": {
          "en": "DR001",
          "ar": "DR001"
        },
        "disposition": {
          "en": "Home",
          "ar": "إلى المنزل"
        }
      }
    ],
    "page": 0,
    "size": 50,
    "totalElements": 2,
    "totalPages": 1,
    "last": true
  },
  "timestamp": "2026-12-23T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-pmr-patients-patientrid-results"></a>
### Results tab: lab and radiology result lines, critical and abnormal first

`GET /api/v1/pmr/patients/{patientRid}/results`

One line per observation across all encounters (GAP-006): critical (HH, LL, AA) first, then abnormal, then newest. category lab | rad; abnormalOnly; encounterRid (one encounter). Each line: resultRid (to acknowledge), observationRid, encounterRid, test, value, unit, flag (HL7 table 0078), status (preliminary | final | corrected), acknowledged, and unread for the caller (newer than their last POST .../results/seen). Paged: size 1-100, default 50. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read |
| Success | `200 OK` — envelope → `data`: paged [ResultLine](#resultline) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `category` | string | no | lab or rad |
| `abnormalOnly` | boolean | no | Only abnormal lines (flag other than N) |
| `encounterRid` | integer | no | Only this encounter's results |
| `page` | integer | no | 0-based page |
| `size` | integer | no | Page size, 1-100, default 50 |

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
        "resultRid": 5521,
        "observationRid": 90211,
        "encounterRid": 1042,
        "test": "Potassium [Moles/volume] in Serum or Plasma",
        "value": "6.8",
        "unit": "mmol/L",
        "flag": "HH",
        "status": "final",
        "category": "lab",
        "at": "2026-12-22T06:40:00Z",
        "acknowledged": false,
        "unread": true
      },
      {
        "resultRid": 5521,
        "observationRid": 90212,
        "encounterRid": 1042,
        "test": "Sodium [Moles/volume] in Serum or Plasma",
        "value": "131",
        "unit": "mmol/L",
        "flag": "L",
        "status": "final",
        "category": "lab",
        "at": "2026-12-22T06:40:00Z",
        "acknowledged": false,
        "unread": true
      },
      {
        "resultRid": 5490,
        "observationRid": 90150,
        "encounterRid": 1042,
        "test": "XR Chest 2 Views",
        "value": "Right lower lobe consolidation",
        "status": "preliminary",
        "category": "rad",
        "at": "2026-12-20T11:05:00Z",
        "acknowledged": false,
        "unread": false
      }
    ],
    "page": 0,
    "size": 50,
    "totalElements": 3,
    "totalPages": 1,
    "last": true
  },
  "timestamp": "2026-12-23T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-pmr-patients-patientrid-results-seen"></a>
### Mark the patient's results as reviewed by the caller

`POST /api/v1/pmr/patients/{patientRid}/results/seen`

Call when the Results tab opens or on Mark all as reviewed. Stores the time of the patient's newest result of the types the caller may read for this user only: unread on GET .../results, newAbnormal on the summary and newResults on the board clear for this user; later results are unread again. 204 with no body (also when there is nothing to mark). Another tenant's patient is 404.

| | |
|---|---|
| Permission | `LABORATORY_READ` or `RADIOLOGY_READ` (marks the types you may read) |
| Success | `204 No Content` — no body |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "code": 204
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


<a id="get-pmr-patients-patientrid-orders"></a>
### Orders tab: lab and radiology orders across encounters, newest first

`GET /api/v1/pmr/patients/{patientRid}/orders`

GAP-018. Filters: status (ordered | in-progress | completed | cancelled), from / to (order date, yyyy-MM-dd, UTC, both inclusive), encounterRid. Each order: orderRid, encounterRid, category, code (LOINC or procedure code: backend only, never shown), display, status, priority (routine | urgent | stat), orderedAt, orderedBy + orderedByDisplay. Paged: size 1-100, default 50. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `LABORATORY_READ` or `RADIOLOGY_READ`; the list holds only the types you may read |
| Success | `200 OK` — envelope → `data`: paged [OrderItem](#orderitem) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `status` | string | no | ordered, in-progress, completed or cancelled |
| `encounterRid` | integer | no | Only this encounter's orders |
| `page` | integer | no | 0-based page |
| `size` | integer | no | Page size, 1-100, default 50 |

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
        "orderRid": 7310,
        "encounterRid": 1042,
        "category": "lab",
        "code": "2823-3",
        "display": "Potassium [Moles/volume] in Serum or Plasma",
        "status": "completed",
        "priority": "stat",
        "orderedAt": "2026-12-22T05:55:00Z",
        "orderedBy": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
        "orderedByDisplay": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
        }
      },
      {
        "orderRid": 7288,
        "encounterRid": 1042,
        "category": "rad",
        "code": "36643-5",
        "display": "XR Chest 2 Views",
        "status": "in-progress",
        "priority": "routine",
        "orderedAt": "2026-12-20T09:10:00Z",
        "orderedBy": "DR001",
        "orderedByDisplay": {
          "en": "DR001",
          "ar": "DR001"
        }
      }
    ],
    "page": 0,
    "size": 50,
    "totalElements": 2,
    "totalPages": 1,
    "last": true
  },
  "timestamp": "2026-12-23T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### PanelSummary

Results and orders are of the types the caller may read only; a section the caller cannot read is left out.

| Field | Type |
|---|---|
| `currentEncounter` | [CurrentEncounter](#currentencounter) |
| `visitHistory` | [VisitHistory](#visithistory) |
| `safety` | [Safety](#safety) |
| `ordersResults` | [OrdersResults](#ordersresults) |
| `latestVitals` | [VitalsPoint](#vitalspoint) |
| `earlyWarning` | [EarlyWarning](#earlywarning) |
| `activeDiagnoses` | [DiagnosisItem](#diagnosisitem)[] |

### Visit

One row of the Visits tab. end is null while the encounter is open; location, attending, attendingDisplay, mainDiagnosis and disposition are left out when unknown. disposition (HL7 table 0112 text) is there once the encounter was discharged.

| Field | Type |
|---|---|
| `encounterRid` | integer |
| `patientClass` | string |
| `state` | string |
| `start` | string (date-time, UTC) |
| `end` | string (date-time, UTC) |
| `branchPlateCode` | string |
| `location` | string |
| `attending` | string |
| `attendingDisplay` | [I18nText](#i18ntext) |
| `mainDiagnosis` | [DiagnosisItem](#diagnosisitem) |
| `disposition` | [I18nText](#i18ntext) |

### ResultLine

One observation of a result. flag is HL7 table 0078 (N, H, L, HH, LL, A, AA), left out when the line has none; status preliminary | final | corrected; acknowledged is true once the result's critical value was acknowledged; unread is per caller (results after the time they last marked the patient's results seen).

| Field | Type |
|---|---|
| `resultRid` | integer |
| `observationRid` | integer |
| `encounterRid` | integer |
| `test` | string |
| `value` | string |
| `unit` | string |
| `flag` | string |
| `status` | string |
| `category` | string |
| `at` | string (date-time, UTC) |
| `acknowledged` | boolean |
| `unread` | boolean |

### OrderItem

One order of the Orders tab. code is LOINC (lab) or the procedure code (rad), for integration only (never shown); display is the service name. orderedBy is the stored ordering provider (a user id or free text) and orderedByDisplay its name, as attendingDisplay.

| Field | Type |
|---|---|
| `orderRid` | integer |
| `encounterRid` | integer |
| `category` | string |
| `code` | string |
| `display` | string |
| `status` | string |
| `priority` | string |
| `orderedAt` | string (date-time, UTC) |
| `orderedBy` | string |
| `orderedByDisplay` | [I18nText](#i18ntext) |

### CurrentEncounter

The encounter shown (requested, else latest open, else latest). losDays: calendar days since the start.

| Field | Type |
|---|---|
| `encounterRid` | integer |
| `patientClass` | string |
| `state` | string |
| `status` | string |
| `admittedAt` | string (date-time, UTC) |
| `losDays` | integer |
| `location` | string |
| `attending` | string |
| `attendingDisplay` | [I18nText](#i18ntext) |
| `diagnosis` | [DiagnosisItem](#diagnosisitem) |

### VisitHistory

Encounters of the last periodMonths months (cancelled ones excluded). readmissionOf / edReturnOf: the previous encounter a flag is based on (GAP-009).

| Field | Type |
|---|---|
| `periodMonths` | integer |
| `total` | integer |
| `byClass` | Map<String, Integer> |
| `lastVisit` | [LastVisit](#lastvisit) |
| `readmission30d` | boolean |
| `readmissionOf` | integer |
| `edReturn72h` | boolean |
| `edReturnOf` | integer |

### Safety

| Field | Type |
|---|---|
| `criticalUnacknowledged` | [CriticalResult](#criticalresult)[] |

### OrdersResults

pendingLab / pendingRad are left out when the caller may not read that type.

| Field | Type |
|---|---|
| `pendingLab` | integer |
| `pendingRad` | integer |
| `newAbnormal` | integer |
| `latest` | [ResultLine](#resultline)[] |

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

### EarlyWarning

NEWS2 (Royal College of Physicians, 2017), SpO2 scale 1 (GAP-008). score and band are null when a required parameter has no reading in the last 24 hours; insufficientData then lists the missing LOINC codes. band: low | low-medium | medium | high. calculatedAt is the time of the newest reading used. Never estimated.

| Field | Type |
|---|---|
| `score` | integer |
| `band` | string |
| `calculatedAt` | string (date-time, UTC) |
| `parameters` | [Parameter](#parameter)[] |
| `insufficientData` | string[] |

### DiagnosisItem

A diagnosis as the PMR shows it: ICD-10 code (backend only), display in both languages, status active | resolved (entered-in-error only on the Diagnoses tab when asked for), its encounter. type, recordedBy and recordedByDisplay are set on the Diagnoses tab.

| Field | Type |
|---|---|
| `rid` | integer |
| `code` | string |
| `system` | string |
| `display` | [I18nText](#i18ntext) |
| `status` | string |
| `encounterRid` | integer |
| `recordedAt` | string (date-time, UTC) |
| `type` | string |
| `recordedBy` | string |
| `recordedByDisplay` | [I18nText](#i18ntext) |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### LastVisit

The latest encounter before the current one; "class" is its UI class (PatientClass).

| Field | Type |
|---|---|
| `encounterRid` | integer |
| `class` | string |
| `date` | string (date, yyyy-MM-dd) |

### CriticalResult

A critical observation (HH, LL, AA) of a result not acknowledged yet.

| Field | Type |
|---|---|
| `resultRid` | integer |
| `observationRid` | integer |
| `encounterRid` | integer |
| `test` | string |
| `value` | string |
| `unit` | string |
| `flag` | string |
| `at` | string (date-time, UTC) |

### Parameter

One scored parameter: the LOINC code of the reading (or of the parameter), its points, when it was taken.

| Field | Type |
|---|---|
| `code` | string |
| `points` | integer |
| `at` | string (date-time, UTC) |
