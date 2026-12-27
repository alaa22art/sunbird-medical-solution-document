# PMR — Allergies

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

The S12 allergies tab: list a patient's allergies and NKA / NKDA statements, record an allergy or a "no known allergies" statement, and change an allergy's status.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/patients/{patientRid}/allergies`](#get-pmr-patients-patientrid-allergies) | `ALLERGY_READ` | Allergies tab: allergy list, status and the NKA / NKDA assertion |
| `POST` | [`/api/v1/pmr/patients/{patientRid}/allergies`](#post-pmr-patients-patientrid-allergies) | `ALLERGY_CREATE` | Record an allergy, or assert no known allergies (NKA / NKDA) |
| `PATCH` | [`/api/v1/pmr/allergies/{allergyRid}`](#patch-pmr-allergies-allergyrid) | `ALLERGY_CREATE` | Change an allergy's clinical or verification status |

## Details

<a id="get-pmr-patients-patientrid-allergies"></a>
### Allergies tab: allergy list, status and the NKA / NKDA assertion

`GET /api/v1/pmr/patients/{patientRid}/allergies`

status is derived as on the banner: ALG_HIGH (an active allergy with criticality high), ALG (any active allergy), NKA (an active NKA / NKDA assertion and no active allergy) or NR (nothing recorded: never show it as NKA). items: every allergy except those entered in error, active first, high criticality first, newest first; FHIR AllergyIntolerance with the substance in SNOMED CT (show substance.display, never the code) and the version to send back in PATCH /pmr/allergies/{allergyRid}. assertion: the active NKA (SNOMED CT 716186003) or NKDA (409137002) assertion, with who asserted it and when; null when there is none. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `ALLERGY_READ` |
| Success | `200 OK` — envelope → `data`: [AllergyView](#allergyview) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "status": "ALG_HIGH",
    "items": [
      {
        "rid": 51,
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
        "reaction": "Anaphylaxis",
        "reactionSeverity": "severe",
        "recordedAt": "2026-01-10T11:05:00Z",
        "onset": null,
        "version": 0
      },
      {
        "rid": 38,
        "substance": {
          "system": "http://snomed.info/sct",
          "code": "256349002",
          "display": {
            "en": "Peanut",
            "ar": "فول سوداني"
          }
        },
        "type": "allergy",
        "category": "food",
        "criticality": "low",
        "clinicalStatus": "resolved",
        "verificationStatus": "confirmed",
        "reaction": null,
        "reactionSeverity": null,
        "recordedAt": "2024-05-02T08:00:00Z",
        "onset": "2010-01-01T00:00:00Z",
        "version": 2
      }
    ],
    "assertion": null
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


<a id="post-pmr-patients-patientrid-allergies"></a>
### Record an allergy, or assert no known allergies (NKA / NKDA)

`POST /api/v1/pmr/patients/{patientRid}/allergies`

Either assertion (NKA or NKDA, stored with SNOMED CT 716186003 / 409137002) or an allergy (substance { system: http://snomed.info/sct, code, display { en, ar } } and the FHIR fields: type allergy | intolerance (default allergy), category, criticality, clinicalStatus active | inactive | resolved (default active), verificationStatus unconfirmed | presumed | confirmed | refuted (default unconfirmed), reaction, reactionSeverity, onset), never both (422). A new active allergy retracts the patient's active NKA / NKDA assertions. An assertion while an allergy is active is 409 CONFLICT, and the same assertion twice is 409 CONFLICT. encounterRid (optional) must be an open encounter of the patient (404 / 409 ENCOUNTER_CLOSED). Recorded with entry_source MANUAL, in emr_allergy_log and the audit log; the banner shows it at once, the board within a few seconds. 201 with data.rid (the allergy or the assertion). Another tenant's patient is 404.

| | |
|---|---|
| Permission | `ALLERGY_CREATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [RecordAllergyRequest](#recordallergyrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "encounterRid": 83,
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
  "reaction": "Anaphylaxis",
  "reactionSeverity": "severe"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 51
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
| 409 | `CONFLICT` | reload and show the message |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-pmr-allergies-allergyrid"></a>
### Change an allergy's clinical or verification status

`PATCH /api/v1/pmr/allergies/{allergyRid}`

Contract addition. Body: version (from GET .../allergies) and clinicalStatus (active | inactive | resolved) and / or verificationStatus (unconfirmed | presumed | confirmed | refuted | entered-in-error). entered-in-error clears clinicalStatus (FHIR), removes the allergy from the tab, banner and board, and is final (a later change is 409 INVALID_STATUS_TRANSITION). An allergy that becomes active retracts the active NKA / NKDA assertions. A stale version is 409 VERSION_CONFLICT. Returns { rid, version }. Logged in emr_allergy_log and the audit log. Another tenant's allergy is 404.

| | |
|---|---|
| Permission | `ALLERGY_CREATE` |
| Success | `200 OK` — envelope → `data`: [Versioned](#versioned) |
| Request body | [UpdateAllergyRequest](#updateallergyrequest) |
| Path | `allergyRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 0,
  "verificationStatus": "entered-in-error"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 51,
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

### AllergyView

status derived as on the banner (ALG_HIGH, ALG, NKA, NR; NR is never NKA), every allergy except those entered in error, and the active NKA / NKDA assertion (null when there is none).

| Field | Type |
|---|---|
| `status` | string |
| `items` | [Item](#item)[] |
| `assertion` | [Assertion](#assertion) |

### Created

data of a PMR create: the new record's rid.

| Field | Type |
|---|---|
| `rid` | integer |

### RecordAllergyRequest

either assertion (NKA | NKDA) or an allergy (substance and the FHIR AllergyIntolerance fields), never both. Checked by PmrAllergyService (422 with the field).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `assertion` | string | no |  |
| `encounterRid` | integer | no |  |
| `substance` | [CodingRequest](#codingrequest) | no |  |
| `type` | string | no |  |
| `category` | string | no |  |
| `criticality` | string | no |  |
| `clinicalStatus` | string | no |  |
| `verificationStatus` | string | no |  |
| `reaction` | string | no |  |
| `reactionSeverity` | string | no |  |
| `onset` | string (date-time) | no |  |

### Versioned

data of a PMR edit: the record's rid and its new version.

| Field | Type |
|---|---|
| `rid` | integer |
| `version` | integer |

### UpdateAllergyRequest

a status change (FHIR clinicalStatus and / or verificationStatus, entered-in-error included) with the version read.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `version` | integer | no |  |
| `clinicalStatus` | string | no |  |
| `verificationStatus` | string | no |  |

### Item

FHIR AllergyIntolerance, with the version to send back in PATCH /pmr/allergies/{rid}.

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
| `onset` | string (date-time, UTC) |
| `version` | integer |

### Assertion

NKA (SNOMED CT 716186003) or NKDA (409137002), who asserted it and when.

| Field | Type |
|---|---|
| `type` | string |
| `code` | [Coding](#coding) |
| `assertedBy` | string |
| `assertedByDisplay` | [I18nText](#i18ntext) |
| `assertedAt` | string (date-time, UTC) |

### CodingRequest

A coded value sent by the UI: code system URI, code and its display { en, ar }.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `system` | string | no |  |
| `code` | string | no |  |
| `display` | [I18nText](#i18ntext) | no |  |

### Coding

A code from a standard code system, for integration; the UI shows display, never code.

| Field | Type |
|---|---|
| `system` | string |
| `code` | string |
| `display` | [I18nText](#i18ntext) |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
