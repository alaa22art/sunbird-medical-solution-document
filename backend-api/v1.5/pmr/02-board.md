# PMR — Patient board

> API **v1.5** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Plate cards for the patient board: one per open encounter plus encounters closed in the last 24 hours, with filter counts.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/board`](#get-pmr-board) | `PMR_READ` | Plate cards for the patient board, with filter counts |

## Details

<a id="get-pmr-board"></a>
### Plate cards for the patient board, with filter counts

`GET /api/v1/pmr/board`

Open encounters and those closed in the last 24 hours of the caller's tenant, as plate cards with every display value computed (mrnDisplay, ageDisplay, stay, names, allergyStatus, flags D/I/F/V/N). Branch: X-Branch-Id, else branchId, else all branches. counts.byClass ignores patientClass and counts.byEncounterState ignores encounterState. Sorted by branch, ward, room, bed, name. nationality is null without PMR_VIEW_NATIONALITY. newResults counts the results of the types the caller may read since they last marked them seen. The board is refreshed a few seconds after each EMR change.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [BoardPage](#boardpage) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `branchId` | string (uuid) | no | Branch when X-Branch-Id is not sent |
| `patientClass` | string | no | IP, OP, ED, DC or PA |
| `encounterState` | string | no | ACTIVE (default: open + closed in the last 24 h), OPEN or CLOSED |
| `q` | string | no | MRN, visit number, national id or name (en or ar) |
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
        "patientRid": 1,
        "encounterRid": 1,
        "mrn": "00123456",
        "mrnDisplay": "0012 3456",
        "name": {
          "en": "Ahmed AL-RASHIDI",
          "ar": "أحمد الرشيدي"
        },
        "sex": "M",
        "birthDate": "1972-03-12",
        "ageDisplay": "54y",
        "nationality": {
          "iso2": "SA",
          "name": {
            "en": "Saudi Arabia",
            "ar": "المملكة العربية السعودية"
          }
        },
        "patientClass": "IP",
        "branch": {
          "id": "44444444-4444-4444-8444-444444444444",
          "plateCode": "OLY",
          "name": {
            "en": "Olaya",
            "ar": "العليا"
          }
        },
        "location": {
          "ward": "MED",
          "bed": "12-B",
          "display": "MED 12-B"
        },
        "attending": {
          "id": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
          "display": "Khalid Al-Harbi"
        },
        "attendingDisplay": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
        },
        "encounterState": "OPEN",
        "stay": {
          "label": "day",
          "value": "5"
        },
        "allergyStatus": "ALG_HIGH",
        "identityVerified": true,
        "flags": [
          "I",
          "V"
        ],
        "variants": {
          "deceased": false,
          "unidentified": false,
          "nameAlert": false
        },
        "discharge": null,
        "newResults": 2
      },
      {
        "patientRid": 4,
        "encounterRid": 7,
        "mrn": "MRN-2026-00004",
        "mrnDisplay": "MRN-2026-00004",
        "name": {
          "en": "Mona FAHAD",
          "ar": "منى فهد"
        },
        "sex": "F",
        "birthDate": "1955-01-01",
        "ageDisplay": "71y",
        "nationality": null,
        "patientClass": "IP",
        "branch": {
          "id": "44444444-4444-4444-8444-444444444444",
          "plateCode": "OLY",
          "name": {
            "en": "Olaya",
            "ar": "العليا"
          }
        },
        "location": {
          "ward": "SUR",
          "bed": "3-A",
          "display": "SUR 3-A"
        },
        "encounterState": "CLOSED",
        "stay": {
          "label": "out",
          "value": "2:10"
        },
        "allergyStatus": "NKA",
        "identityVerified": false,
        "flags": [],
        "variants": {
          "deceased": false,
          "unidentified": false,
          "nameAlert": false
        },
        "discharge": {
          "at": "2026-01-15T07:22:00Z",
          "disposition": {
            "en": "Home",
            "ar": "إلى المنزل"
          }
        },
        "newResults": 0
      }
    ],
    "page": 0,
    "size": 50,
    "totalElements": 2,
    "totalPages": 1,
    "last": true,
    "counts": {
      "byClass": {
        "ALL": 2,
        "IP": 2,
        "OP": 0,
        "ED": 0,
        "DC": 0,
        "PA": 0
      },
      "byEncounterState": {
        "ACTIVE": 2,
        "OPEN": 1,
        "CLOSED": 1
      }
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
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### BoardPage

the standard paged shape plus the filter counts. byClass ignores the class filter and byEncounterState ignores the state filter, so the tabs show what each choice would give.

| Field | Type |
|---|---|
| `content` | [PlateCard](#platecard)[] |
| `page` | integer |
| `size` | integer |
| `totalElements` | integer |
| `totalPages` | integer |
| `last` | boolean |
| `counts` | [Counts](#counts) |

### PlateCard

One card of the patient board. Every display value (mrnDisplay, ageDisplay, stay, names) is computed by the server; the UI renders it as is. location, attending and attendingDisplay are left out when unknown (attending.id is the stored value: a user id or free text; attendingDisplay the user's names, decision 14); nationality is null when unknown or when the caller lacks PMR_VIEW_NATIONALITY.

| Field | Type |
|---|---|
| `patientRid` | integer |
| `encounterRid` | integer |
| `mrn` | string |
| `mrnDisplay` | string |
| `name` | [I18nText](#i18ntext) |
| `sex` | string |
| `birthDate` | string (date, yyyy-MM-dd) |
| `ageDisplay` | string |
| `nationality` | [Nationality](#nationality) |
| `patientClass` | string |
| `branch` | [BranchRef](#branchref) |
| `location` | [Location](#location) |
| `attending` | [Attending](#attending) |
| `attendingDisplay` | [I18nText](#i18ntext) |
| `encounterState` | string |
| `stay` | [Stay](#stay) |
| `allergyStatus` | string |
| `identityVerified` | boolean |
| `flags` | string[] |
| `variants` | [Variants](#variants) |
| `discharge` | [Discharge](#discharge) |
| `newResults` | integer |

### Counts

| Field | Type |
|---|---|
| `byClass` | Map<String, Integer> |
| `byEncounterState` | Map<String, Integer> |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### Nationality

| Field | Type |
|---|---|
| `iso2` | string |
| `name` | [I18nText](#i18ntext) |

### BranchRef

A branch as the PMR shows it: id, 3-letter plate code, names.

| Field | Type |
|---|---|
| `id` | string (uuid) |
| `plateCode` | string |
| `name` | [I18nText](#i18ntext) |

### Location

| Field | Type |
|---|---|
| `ward` | string |
| `bed` | string |
| `display` | string |

### Attending

| Field | Type |
|---|---|
| `id` | string |
| `display` | string |

### Stay

label day / time / out / died; value is ready to show.

| Field | Type |
|---|---|
| `label` | string |
| `value` | string |

### Variants

| Field | Type |
|---|---|
| `deceased` | boolean |
| `unidentified` | boolean |
| `nameAlert` | boolean |

### Discharge

| Field | Type |
|---|---|
| `at` | string (date-time, UTC) |
| `disposition` | [I18nText](#i18ntext) |
