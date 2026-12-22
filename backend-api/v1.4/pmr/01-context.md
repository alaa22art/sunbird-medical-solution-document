# PMR — Context

> API **v1.4** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Load once after sign-in: the tenant, the branches the user may use (with plate codes), the user's roles and permission codes, and saved PMR UI preferences.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/context`](#get-pmr-context) | `PMR_READ` | Context of the PMR screens |

## Details

<a id="get-pmr-context"></a>
### Context of the PMR screens

`GET /api/v1/pmr/context`

The caller's tenant, its live branches (id, 3-letter plateCode, names in en/ar), the caller's role codes and permission codes, and the saved PMR UI preferences ({} until the first save; then with their version). Call once when the PMR opens. Platform admins send X-Tenant-Id.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [PmrContextResponse](#pmrcontextresponse) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "tenant": {
      "id": "11111111-1111-4111-8111-111111111111",
      "code": "AR-MED-001",
      "name": {
        "en": "Al-Riyadh Medical Group",
        "ar": "مجموعة الرياض الطبية"
      }
    },
    "branches": [
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "plateCode": "OLY",
        "name": {
          "en": "Olaya",
          "ar": "العليا"
        }
      },
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "plateCode": "NRT",
        "name": {
          "en": "North",
          "ar": "الشمال"
        }
      }
    ],
    "roles": [
      "DOCTOR"
    ],
    "permissions": [
      "PMR_READ",
      "ALLERGY_READ",
      "ALLERGY_CREATE",
      "MEDICATION_READ",
      "ENCOUNTER_LATE_ENTRY",
      "LABORATORY_READ",
      "LABORATORY_CREATE",
      "VITALS_CREATE",
      "DIAGNOSIS_CREATE"
    ],
    "preferences": {
      "lastTab": "results",
      "density": "rows",
      "groupBy": "ward",
      "version": 3
    }
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### PmrContextResponse

the tenant, its branches, the caller's roles and permission codes, and the saved PMR UI preferences ({} until the first save; "version" is added once saved).

| Field | Type |
|---|---|
| `tenant` | [Tenant](#tenant) |
| `branches` | [BranchRef](#branchref)[] |
| `roles` | string[] |
| `permissions` | string[] |
| `preferences` | object |

### Tenant

| Field | Type |
|---|---|
| `id` | string (uuid) |
| `code` | string |
| `name` | [I18nText](#i18ntext) |

### BranchRef

A branch as the PMR shows it: id, 3-letter plate code, names.

| Field | Type |
|---|---|
| `id` | string (uuid) |
| `plateCode` | string |
| `name` | [I18nText](#i18ntext) |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
