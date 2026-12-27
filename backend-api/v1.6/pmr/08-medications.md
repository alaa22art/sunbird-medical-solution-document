# PMR — Medications

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

The medications tab: list a patient's medications, record one, and change it (dose, status).

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/patients/{patientRid}/medications`](#get-pmr-patients-patientrid-medications) | `MEDICATION_READ` | Medications tab: the patient's medication statements |
| `POST` | [`/api/v1/pmr/patients/{patientRid}/medications`](#post-pmr-patients-patientrid-medications) | `MEDICATION_CREATE` | Record a medication statement |
| `PATCH` | [`/api/v1/pmr/medications/{medicationRid}`](#patch-pmr-medications-medicationrid) | `MEDICATION_CREATE` | Change a medication's status or end |

## Details

<a id="get-pmr-patients-patientrid-medications"></a>
### Medications tab: the patient's medication statements

`GET /api/v1/pmr/patients/{patientRid}/medications`

GAP-022. FHIR MedicationStatement rows, active first, then the latest start first. status filters by FHIR MedicationStatement.status (active | completed | entered-in-error | intended | stopped | on-hold | unknown | not-taken); without it, every medication except those entered in error. Each: medicationRid, encounterRid, display { en, ar }, drug (ATC http://www.whocc.no/atc or SFDA coding, for integration), dose ready to show (\"500 mg\") and doseQuantity { value, unit (UCUM) }, route ready to show (English) and routeCode (SNOMED CT, display { en, ar }), frequency, status, start, end (null while it goes on) and version (for PATCH). An empty list is [] with status 200: show \"No medications recorded\", never \"No medications\". Another tenant's patient is 404.

| | |
|---|---|
| Permission | `MEDICATION_READ` |
| Success | `200 OK` — envelope → `data`: [MedicationItem](#medicationitem)[] |
| Path | `patientRid` |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `status` | string | no | FHIR MedicationStatement.status |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": [
    {
      "medicationRid": 17,
      "encounterRid": 83,
      "display": {
        "en": "Amoxicillin 500 mg capsule",
        "ar": "أموكسيسيلين ٥٠٠ ملغ كبسولة"
      },
      "drug": {
        "system": "http://www.whocc.no/atc",
        "code": "J01CA04",
        "display": {
          "en": "Amoxicillin 500 mg capsule",
          "ar": "أموكسيسيلين ٥٠٠ ملغ كبسولة"
        }
      },
      "dose": "500 mg",
      "doseQuantity": {
        "value": 500,
        "unit": "mg"
      },
      "route": "Oral",
      "routeCode": {
        "system": "http://snomed.info/sct",
        "code": "26643006",
        "display": {
          "en": "Oral",
          "ar": "عن طريق الفم"
        }
      },
      "frequency": "Every 8 hours",
      "status": "active",
      "start": "2026-01-12T08:00:00Z",
      "end": null,
      "version": 0
    }
  ],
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


<a id="post-pmr-patients-patientrid-medications"></a>
### Record a medication statement

`POST /api/v1/pmr/patients/{patientRid}/medications`

Contract addition (nothing recorded medications before). drug { system: http://www.whocc.no/atc (ATC) or http://nphies.sa/terminology/CodeSystem/medication-codes (SFDA), code, display { en (required), ar } }; doseQuantity { value > 0, unit (UCUM) }; routeCode { system: http://snomed.info/sct, code, display { en (required), ar } }; frequency (text); status (default active; not entered-in-error); start, end (end not before start); encounterRid (optional, an open encounter of the patient: 404 / 409 ENCOUNTER_CLOSED). Recorded with entry_source MANUAL, in emr_medication_log and the audit log. 201 with data.rid. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `MEDICATION_CREATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [RecordMedicationRequest](#recordmedicationrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 83,
  "drug": {
    "system": "http://www.whocc.no/atc",
    "code": "J01CA04",
    "display": {
      "en": "Amoxicillin 500 mg capsule",
      "ar": "أموكسيسيلين ٥٠٠ ملغ كبسولة"
    }
  },
  "doseQuantity": {
    "value": 500,
    "unit": "mg"
  },
  "routeCode": {
    "system": "http://snomed.info/sct",
    "code": "26643006",
    "display": {
      "en": "Oral",
      "ar": "عن طريق الفم"
    }
  },
  "frequency": "Every 8 hours",
  "status": "active",
  "start": "2026-01-12T08:00:00Z"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 17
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
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-pmr-medications-medicationrid"></a>
### Change a medication's status or end

`PATCH /api/v1/pmr/medications/{medicationRid}`

Contract addition. Body: version (from GET .../medications) and status (FHIR MedicationStatement.status) and / or end. end must not be before start. entered-in-error hides the medication from the tab and is final (a later change is 409 INVALID_STATUS_TRANSITION). A stale version is 409 VERSION_CONFLICT. Returns { rid, version }. Logged in emr_medication_log and the audit log. Another tenant's medication is 404.

| | |
|---|---|
| Permission | `MEDICATION_CREATE` |
| Success | `200 OK` — envelope → `data`: [Versioned](#versioned) |
| Request body | [UpdateMedicationRequest](#updatemedicationrequest) |
| Path | `medicationRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 0,
  "status": "stopped",
  "end": "2026-01-15T09:00:00Z"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 17,
    "version": 1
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
| 409 | `VERSION_CONFLICT` | reload the record, re-apply the edit, resubmit with the new version |
| 409 | `INVALID_STATUS_TRANSITION` | reload; offer only the allowed next statuses |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### MedicationItem

A FHIR MedicationStatement as the Medications tab shows it: display, dose and route ready to show, the coded drug (ATC or SFDA), doseQuantity (UCUM) and routeCode (SNOMED CT) for integration, status, start / end, and the version for PATCH. Unknown values are left out; end is null while the medication goes on.

| Field | Type |
|---|---|
| `medicationRid` | integer |
| `encounterRid` | integer |
| `display` | [I18nText](#i18ntext) |
| `drug` | [Coding](#coding) |
| `dose` | string |
| `doseQuantity` | [DoseQuantity](#dosequantity) |
| `route` | string |
| `routeCode` | [Coding](#coding) |
| `frequency` | string |
| `status` | string |
| `start` | string (date-time, UTC) |
| `end` | string (date-time, UTC) |
| `version` | integer |

### Created

data of a PMR create: the new record's rid.

| Field | Type |
|---|---|
| `rid` | integer |

### RecordMedicationRequest

a FHIR MedicationStatement. drug: ATC (http://www.whocc.no/atc) or SFDA code with display { en, ar }; doseQuantity in UCUM; routeCode in SNOMED CT; status defaults to active. Checked by PmrMedicationService (422 with the field).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `encounterRid` | integer | no |  |
| `drug` | [CodingRequest](#codingrequest) | no |  |
| `doseQuantity` | [DoseQuantity](#dosequantity) | no |  |
| `routeCode` | [CodingRequest](#codingrequest) | no |  |
| `frequency` | string | no |  |
| `status` | string | no |  |
| `start` | string (date-time) | no |  |
| `end` | string (date-time) | no |  |

### Versioned

data of a PMR edit: the record's rid and its new version.

| Field | Type |
|---|---|
| `rid` | integer |
| `version` | integer |

### UpdateMedicationRequest

a new status and / or end, with the version read.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `version` | integer | no |  |
| `status` | string | no |  |
| `end` | string (date-time) | no |  |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### Coding

A code from a standard code system, for integration; the UI shows display, never code.

| Field | Type |
|---|---|
| `system` | string |
| `code` | string |
| `display` | [I18nText](#i18ntext) |

### DoseQuantity

UCUM quantity, e.g. { value: 500, unit: "mg" }.

| Field | Type |
|---|---|
| `value` | number |
| `unit` | string |

### CodingRequest

A coded value sent by the UI: code system URI, code and its display { en, ar }.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `system` | string | no |  |
| `code` | string | no |  |
| `display` | [I18nText](#i18ntext) | no |  |
