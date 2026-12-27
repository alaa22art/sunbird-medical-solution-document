# PMR — Practitioners

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Doctors and nurses of the tenant, for the attending and provider pickers. Send the chosen `userId` as the attending in EMR encounter / ADT requests and as `provider` in PMR appointment booking.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/practitioners`](#get-pmr-practitioners) | `PMR_READ` | Practitioners of the tenant, for the attending pickers |

## Details

<a id="get-pmr-practitioners"></a>
### Practitioners of the tenant, for the attending pickers

`GET /api/v1/pmr/practitioners`

Active users of the caller's tenant with a clinical role (DOCTOR, NURSE), sorted by family and given name. display is the name in en/ar (a missing language repeats the other). Send userId as attendingProvider (POST /emr/encounters) or attendingProviderId (ADT); the responses then show attendingDisplay with these names. q matches the name (en or ar), username or employee id; % and _ are plain characters. Paged: size 1-100, default 50.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: paged [Practitioner](#practitioner) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `q` | string | no | Name (en or ar), username or employee id |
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
        "userId": "7d1f0c2e-5b3a-4c8e-9f21-6a0b4c3d2e1f",
        "display": {
          "en": "Khalid Al-Harbi",
          "ar": "خالد الحربي"
        },
        "roles": [
          "DOCTOR"
        ]
      },
      {
        "userId": "2b9e4f61-0c7d-4a3e-8b15-9d2f6c4a1e07",
        "display": {
          "en": "Noura Saleh",
          "ar": "نورة صالح"
        },
        "roles": [
          "NURSE"
        ]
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### Practitioner

A user of the tenant with a clinical role (FHIR Practitioner), for the attending pickers. userId is what the screens send as attendingProvider / attendingProviderId.

| Field | Type |
|---|---|
| `userId` | string (uuid) |
| `display` | [I18nText](#i18ntext) |
| `roles` | string[] |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |
