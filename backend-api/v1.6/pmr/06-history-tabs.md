# PMR — Vitals, diagnoses and appointments tabs

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

A patient's history across all encounters: vitals with NEWS2 per time point, diagnoses, and appointments (upcoming / past), filtered on the server.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/patients/{patientRid}/vitals`](#get-pmr-patients-patientrid-vitals) | `VITALS_READ` | Vitals tab: latest values, trend series and NEWS2 across encounters |
| `GET` | [`/api/v1/pmr/patients/{patientRid}/diagnoses`](#get-pmr-patients-patientrid-diagnoses) | `PMR_READ` | Diagnoses tab: diagnosis history across encounters, newest first |
| `GET` | [`/api/v1/pmr/patients/{patientRid}/appointments`](#get-pmr-patients-patientrid-appointments) | `APPOINTMENT_MGMT_READ` | Appointments tab: the patient's upcoming or past appointments |

## Details

<a id="get-pmr-patients-patientrid-vitals"></a>
### Vitals tab: latest values, trend series and NEWS2 across encounters

`GET /api/v1/pmr/patients/{patientRid}/vitals`

GAP-019. Readings of the patient recorded from `from` to `to` (ISO-8601 date-time, both inclusive; default the 7 days up to now; at most 90 days, else 422), of every encounter or of encounterRid. from / to in the response: the range used. latest: the newest value of each vital sign in the range (left out without any). series: one point per recording time, oldest first, each with its encounterRid (for the trend charts). LOINC codes as in EMR: 8867-4 hr, 8480-6 / 8462-4 bpSys / bpDia, 9279-1 rr, 59408-5 or 2708-6 spo2, 8310-5 tempC. earlyWarningScore: NEWS2 (the Summary's calculation: RCP 2017, SpO2 scale 1) from the latest reading of each parameter in the 24 hours before the end of the range; band low | low-medium | medium | high; null when a required parameter has no reading (never estimated). Another tenant's patient, or an encounterRid of another patient, is 404.

| | |
|---|---|
| Permission | `VITALS_READ` |
| Success | `200 OK` — envelope → `data`: [VitalsView](#vitalsview) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `encounterRid` | integer | no | Only this encounter's readings |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "from": "2026-01-08T09:32:00Z",
    "to": "2026-01-15T09:32:00Z",
    "latest": {
      "at": "2026-01-15T08:00:00Z",
      "hr": 92,
      "bpSys": 118,
      "bpDia": 74,
      "rr": 19,
      "spo2": 95,
      "tempC": 37.9
    },
    "series": [
      {
        "at": "2026-01-14T20:00:00Z",
        "hr": 98,
        "bpSys": 112,
        "bpDia": 70,
        "rr": 21,
        "spo2": 94,
        "tempC": 38.4,
        "encounterRid": 83
      },
      {
        "at": "2026-01-15T08:00:00Z",
        "hr": 92,
        "bpSys": 118,
        "bpDia": 74,
        "rr": 19,
        "spo2": 95,
        "tempC": 37.9,
        "encounterRid": 83
      }
    ],
    "earlyWarningScore": {
      "name": "NEWS2",
      "value": 3,
      "band": "low",
      "calculatedAt": "2026-01-15T08:00:00Z"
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
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-pmr-patients-patientrid-diagnoses"></a>
### Diagnoses tab: diagnosis history across encounters, newest first

`GET /api/v1/pmr/patients/{patientRid}/diagnoses`

GAP-020. Every diagnosis of the patient in the tenant, all encounters and branches, newest first. status: active | resolved | entered-in-error; without it, every diagnosis except those entered in error. Each: rid, encounterRid, type (primary | secondary | admitting | working | discharge), code (ICD-10) with system http://hl7.org/fhir/sid/icd-10, display { en, ar }, status, recordedAt, recordedBy (the stored diagnosing provider, else the user who recorded it) and recordedByDisplay (the user's names, or the stored value). Paged: size 1-100, default 50. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: paged [DiagnosisItem](#diagnosisitem) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `status` | string | no | active, resolved or entered-in-error |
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
        "rid": 412,
        "code": "J18.9",
        "system": "http://hl7.org/fhir/sid/icd-10",
        "display": {
          "en": "Pneumonia, unspecified organism",
          "ar": "التهاب رئوي، كائن حي غير محدد"
        },
        "status": "active",
        "encounterRid": 83,
        "recordedAt": "2026-01-11T09:12:00Z",
        "type": "primary",
        "recordedBy": "6f1c2a9e-4b7d-4c3e-9a1f-2d8e5b7c0a41",
        "recordedByDisplay": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
        }
      },
      {
        "rid": 377,
        "code": "E11.9",
        "system": "http://hl7.org/fhir/sid/icd-10",
        "display": {
          "en": "Type 2 diabetes mellitus without complications",
          "ar": "داء السكري من النوع الثاني بدون مضاعفات"
        },
        "status": "resolved",
        "encounterRid": 61,
        "recordedAt": "2025-09-02T14:40:00Z",
        "type": "secondary",
        "recordedBy": "DR001",
        "recordedByDisplay": {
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
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-pmr-patients-patientrid-appointments"></a>
### Appointments tab: the patient's upcoming or past appointments

`GET /api/v1/pmr/patients/{patientRid}/appointments`

GAP-021. Only this patient's appointments, filtered by the server. when: upcoming (start from now, soonest first; the default), past (start before now, newest first) or all (newest first). from / to: start date (yyyy-MM-dd, UTC, both inclusive). status: FHIR Appointment.status; the EMR statuses map as SCHEDULED and MODIFIED → booked, CANCELLED → cancelled; arrived, fulfilled and noshow are accepted but not produced yet (the EMR does not record them). Each: appointmentRid, start, end (start + duration when no end is stored), clinic, provider (stored value) + providerDisplay, status, reason. Paged: size 1-100, default 50. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: paged [AppointmentItem](#appointmentitem) |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `when` | string | no | upcoming (default), past or all |
| `status` | string | no | booked, arrived, fulfilled, cancelled or noshow |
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
        "appointmentRid": 205,
        "start": "2026-01-20T08:30:00Z",
        "end": "2026-01-20T09:00:00Z",
        "clinic": "CARD",
        "provider": "6f1c2a9e-4b7d-4c3e-9a1f-2d8e5b7c0a41",
        "providerDisplay": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
        },
        "status": "booked",
        "reason": "Follow-up after discharge"
      }
    ],
    "page": 0,
    "size": 50,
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
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### VitalsView

from / to: the range used (UTC). latest: the newest value of each vital sign in the range (left out without any). series: one point per recording time, oldest first, each with its encounterRid. earlyWarningScore: NEWS2 from the latest readings in the 24 hours before the end of the range; null when a required parameter has no reading (never estimated).

| Field | Type |
|---|---|
| `from` | string (date-time, UTC) |
| `to` | string (date-time, UTC) |
| `latest` | [VitalsPoint](#vitalspoint) |
| `series` | [VitalsPoint](#vitalspoint)[] |
| `earlyWarningScore` | [EarlyWarningScore](#earlywarningscore) |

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

### AppointmentItem

One appointment of the patient. status is FHIR Appointment.status mapped from the EMR status (SCHEDULED, MODIFIED → booked; CANCELLED → cancelled). provider is the stored value (a practitioner user id or free text), providerDisplay its names. Unknown values are left out.

| Field | Type |
|---|---|
| `appointmentRid` | integer |
| `start` | string (date-time, UTC) |
| `end` | string (date-time, UTC) |
| `clinic` | string |
| `provider` | string |
| `providerDisplay` | [I18nText](#i18ntext) |
| `status` | string |
| `reason` | string |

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

### EarlyWarningScore

NEWS2 score and band (low | low-medium | medium | high, as the Summary's earlyWarning).

| Field | Type |
|---|---|
| `name` | string |
| `value` | integer |
| `band` | string |
| `calculatedAt` | string (date-time, UTC) |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
