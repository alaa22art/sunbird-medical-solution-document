# PMR — Patient banner

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

The record banner for one patient and encounter: identity, allergies and allergy status, alerts, deceased, attending, and the actions this user may take (`availableActions`).

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/patients/{patientRid}/banner`](#get-pmr-patients-patientrid-banner) | `PMR_READ` | Patient banner and available actions |

## Details

<a id="get-pmr-patients-patientrid-banner"></a>
### Patient banner and available actions

`GET /api/v1/pmr/patients/{patientRid}/banner`

Banner of the patient for one encounter: encounterRid, else the latest open encounter, else the latest one. Name is FAMILY, Given. allergyStatus: ALG_HIGH, ALG, NKA (an active NKA/NKDA assertion and no active allergy) or NR (nothing recorded, never shown as NKA). availableActions = the caller's permissions ∩ encounter state (closed: only LATE_ENTRY) ∩ deceased (no new orders, vitals, appointments, transfers, diagnoses or discharge); the UI shows only these buttons. version is the patient's version. Another tenant's patient, a patient without encounters and an encounter of another patient are 404. Records a VIEW_RECORD audit event (at most once per user, patient and encounter every 15 minutes).

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [BannerResponse](#bannerresponse) |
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
    "patientRid": 1,
    "encounterRid": 1,
    "classChip": {
      "patientClass": "IP",
      "branchPlateCode": "OLY",
      "nationalityIso2": "SA"
    },
    "name": {
      "en": "AL-RASHIDI, Ahmed",
      "ar": "الرشيدي، أحمد"
    },
    "fields": {
      "mrn": "0012 3456",
      "dobAge": "12-Mar-1972 · 54y",
      "sex": "M",
      "location": "OLY · MED 12-B",
      "admitted": "2026-01-11T11:20:00Z",
      "attending": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
      "attendingDisplay": {
        "en": "Khalid Al-Harbi",
        "ar": "خالد الحربي"
      }
    },
    "allergies": [
      {
        "rid": 5,
        "substance": {
          "system": "http://snomed.info/sct",
          "code": "764146007",
          "display": {
            "en": "Penicillin",
            "ar": "بنسلين"
          }
        },
        "type": "allergy",
        "category": "medication",
        "criticality": "high",
        "clinicalStatus": "active",
        "verificationStatus": "confirmed",
        "reaction": "Rash",
        "reactionSeverity": "moderate",
        "recordedAt": "2025-11-02T08:00:00Z"
      }
    ],
    "allergyStatus": "ALG_HIGH",
    "alerts": [
      {
        "code": "I",
        "label": {
          "en": "Contact isolation",
          "ar": "عزل تلامسي"
        },
        "category": {
          "system": "http://terminology.hl7.org/CodeSystem/flag-category",
          "code": "safety"
        },
        "concept": {
          "system": "http://snomed.info/sct",
          "code": "40174006",
          "display": {
            "en": "Contact isolation",
            "ar": "عزل تلامسي"
          }
        },
        "rid": 205,
        "version": 0
      },
      {
        "code": "V",
        "label": {
          "en": "VIP",
          "ar": "شخصية مهمة"
        },
        "category": {
          "system": "http://terminology.hl7.org/CodeSystem/flag-category",
          "code": "admin"
        }
      }
    ],
    "identityVerified": true,
    "deceased": false,
    "encounterState": "OPEN",
    "availableActions": [
      "NEW_ORDER",
      "RECORD_VITALS",
      "TRANSFER",
      "DISCHARGE",
      "UPDATE_DETAILS",
      "BOOK_APPOINTMENT",
      "ADD_DIAGNOSIS",
      "RECORD_ALLERGY"
    ],
    "version": 17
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


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### BannerResponse

availableActions drives the action bar; version is the patient's version, to send back when editing the patient.

| Field | Type |
|---|---|
| `patientRid` | integer |
| `encounterRid` | integer |
| `classChip` | [ClassChip](#classchip) |
| `name` | [I18nText](#i18ntext) |
| `fields` | [Fields](#fields) |
| `allergies` | [AllergyItem](#allergyitem)[] |
| `allergyStatus` | string |
| `alerts` | [Alert](#alert)[] |
| `identityVerified` | boolean |
| `deceased` | boolean |
| `encounterState` | string |
| `availableActions` | string[] |
| `version` | integer |

### ClassChip

nationalityIso2 is null when unknown or when the caller lacks PMR_VIEW_NATIONALITY.

| Field | Type |
|---|---|
| `patientClass` | string |
| `branchPlateCode` | string |
| `nationalityIso2` | string |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### Fields

location, admitted, attending and attendingDisplay are left out when unknown. attending is the stored value (a user id or free text); attendingDisplay the user's names.

| Field | Type |
|---|---|
| `mrn` | string |
| `dobAge` | string |
| `sex` | string |
| `location` | string |
| `admitted` | string (date-time, UTC) |
| `attending` | string |
| `attendingDisplay` | [I18nText](#i18ntext) |

### AllergyItem

FHIR AllergyIntolerance.

| Field | Type |
|---|---|
| `rid` | integer |
| `substance` | [Coding](#coding) |
| `type` | string |
| `category` | string |
| `criticality` | string |
| `clinicalStatus` | string |
| `verificationStatus` | string |
| `reaction` | string |
| `reactionSeverity` | string |
| `recordedAt` | string (date-time, UTC) |

### Alert

FHIR Flag: code is the UI letter, category and concept the coded values. rid and version (for PATCH /pmr/flags/{flagRid}) are left out for the V derived from the patient's VIP mark.

| Field | Type |
|---|---|
| `code` | string |
| `label` | [I18nText](#i18ntext) |
| `category` | [Coding](#coding) |
| `concept` | [Coding](#coding) |
| `rid` | integer |
| `version` | integer |

### Coding

A code from a standard code system, for integration; the UI shows display, never code.

| Field | Type |
|---|---|
| `system` | string |
| `code` | string |
| `display` | [I18nText](#i18ntext) |
