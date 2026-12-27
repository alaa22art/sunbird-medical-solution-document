# PMR — Patient details, ID verification and alerts

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Edit the patient's details from the record, mark the patient's ID as verified (or clear it), and raise or end manual alerts (the banner's alert letters).

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/pmr/patients/{patientRid}/flags`](#post-pmr-patients-patientrid-flags) | `PATIENT_MGMT_UPDATE` | Raise a manual alert |
| `PATCH` | [`/api/v1/pmr/flags/{flagRid}`](#patch-pmr-flags-flagrid) | `PATIENT_MGMT_UPDATE` | Change an alert's status |
| `PATCH` | [`/api/v1/pmr/patients/{patientRid}`](#patch-pmr-patients-patientrid) | `PATIENT_MGMT_UPDATE` | Update details (demographics, contact, nationality) |
| `POST` | [`/api/v1/pmr/patients/{patientRid}/identity-verification`](#post-pmr-patients-patientrid-identity-verification) | `PATIENT_MGMT_UPDATE` | Record that the patient's identity was verified |
| `DELETE` | [`/api/v1/pmr/patients/{patientRid}/identity-verification`](#delete-pmr-patients-patientrid-identity-verification) | `PATIENT_MGMT_UPDATE` | Clear the identity verification |

## Details

<a id="post-pmr-patients-patientrid-flags"></a>
### Raise a manual alert

`POST /api/v1/pmr/patients/{patientRid}/flags`

Contract addition. code V (VIP, HL7 flag-category admin), I (isolation, safety, SNOMED CT 40174006), F (fall risk, safety, 129839007) or D (do not resuscitate, advance-directive, 304253006): the category and SNOMED code are set by the server. N (name alert) is set by the system only: 422. detail { en, ar } (optional, max 500) is shown instead of the default label. periodStart (default now, not in the future) and periodEnd (optional, in the future): the alert disappears after periodEnd. A second active alert with the same letter is 409 CONFLICT. V also marks the patient VIP (emr_patients.is_vip). The banner's alerts show it at once, the board's flags within a few seconds. 201 with data.rid. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PATIENT_MGMT_UPDATE` |
| Success | `201 Created` — envelope → `data`: [Created](#created) |
| Request body | [RecordFlagRequest](#recordflagrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "code": "F",
  "detail": {
    "en": "High fall risk - bed rails up",
    "ar": "خطر سقوط مرتفع - رفع حواجز السرير"
  },
  "periodEnd": "2026-02-15T00:00:00Z"
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 205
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-pmr-flags-flagrid"></a>
### Change an alert's status

`PATCH /api/v1/pmr/flags/{flagRid}`

Contract addition. Body { version, status }: FHIR Flag.status active | inactive | entered-in-error; rid and version come from the banner's alerts. entered-in-error is final (409 INVALID_STATUS_TRANSITION afterwards). A system alert (N) cannot be changed here: 422. Making an alert active again while another of its letter is active is 409 CONFLICT. When a V alert stops being active the patient is no longer VIP. Stale version is 409 VERSION_CONFLICT. Returns { rid, version }. Another tenant's alert is 404.

| | |
|---|---|
| Permission | `PATIENT_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [Versioned](#versioned) |
| Request body | [UpdateFlagRequest](#updateflagrequest) |
| Path | `flagRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 0,
  "status": "inactive"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 205,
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
| 409 | `CONFLICT` | reload and show the message |
| 409 | `VERSION_CONFLICT` | reload the record, re-apply the edit, resubmit with the new version |
| 409 | `INVALID_STATUS_TRANSITION` | reload; offer only the allowed next statuses |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="patch-pmr-patients-patientrid"></a>
### Update details (demographics, contact, nationality)

`PATCH /api/v1/pmr/patients/{patientRid}`

Fields left out keep their value. name: FHIR HumanName per language { en: { given, family }, ar: { given, family } }; birthDate (ISO date, in the past); sex M | F | O | U (administrative-gender); nationalityIso2 (ISO 3166-1 alpha-2) needs PMR_VIEW_NATIONALITY, 403 FORBIDDEN otherwise (the whole request is refused); phone: the mobile number (the other contact fields are kept). version: the one read from the banner; stale is 409 VERSION_CONFLICT. Goes through the EMR patient service (same validation, emr_patient_log and audit). Returns { rid, version }. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PATIENT_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [Versioned](#versioned) |
| Request body | [UpdatePatientRequest](#updatepatientrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 7,
  "name": {
    "en": {
      "given": "Ahmed",
      "family": "Al-Rashidi"
    },
    "ar": {
      "given": "أحمد",
      "family": "الرشيدي"
    }
  },
  "birthDate": "1972-03-12",
  "sex": "M",
  "phone": "+966500000001"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 4021,
    "version": 8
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-pmr-patients-patientrid-identity-verification"></a>
### Record that the patient's identity was verified

`POST /api/v1/pmr/patients/{patientRid}/identity-verification`

Contract addition (GAP-003). Body { method, version }: method is the HL7 v2 table 0203 type of an identifier the patient has (NI national id, PRC iqama, PPN passport, MB insurance member id), else 422 (field method). Sets identity_verified_at / _by and is_unidentified = false: the banner's identityVerified becomes true and the plate's variants.unidentified false. Verifying again records the new check. Stale version is 409 VERSION_CONFLICT. Returns { rid, version }; logged (IDENTITY_VERIFIED) and audited. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PATIENT_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [Versioned](#versioned) |
| Request body | [IdentityVerificationRequest](#identityverificationrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "method": "NI",
  "version": 7
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 4021,
    "version": 8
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
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="delete-pmr-patients-patientrid-identity-verification"></a>
### Clear the identity verification

`DELETE /api/v1/pmr/patients/{patientRid}/identity-verification`

Contract addition (GAP-003), for a verification recorded by mistake. Body { version }. Clears identity_verified_at / _by (is_unidentified is left as it is). A patient who is not verified is 409 INVALID_STATUS_TRANSITION; a stale version 409 VERSION_CONFLICT. Returns 200 { rid, version } (not 204: the UI needs the new version). Logged (IDENTITY_CLEARED) and audited. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PATIENT_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [Versioned](#versioned) |
| Request body | [IdentityVerificationRequest](#identityverificationrequest) |
| Path | `patientRid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 8
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 4021,
    "version": 8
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

### Created

data of a PMR create: the new record's rid.

| Field | Type |
|---|---|
| `rid` | integer |

### RecordFlagRequest

code V | I | F | D (N is set only by the system), optional detail { en, ar } (shown instead of the default label) and period.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `code` | string | no |  |
| `detail` | [I18nText](#i18ntext) | no |  |
| `periodStart` | string (date-time) | no |  |
| `periodEnd` | string (date-time) | no |  |

### Versioned

data of a PMR edit: the record's rid and its new version.

| Field | Type |
|---|---|
| `rid` | integer |
| `version` | integer |

### UpdateFlagRequest

FHIR Flag.status (active | inactive | entered-in-error) and version.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `version` | integer | no |  |
| `status` | string | no |  |

### UpdatePatientRequest

Fields left out keep their value. name is FHIR HumanName per language (given + family); sex is administrative-gender / HL7 v2 table 0001; nationalityIso2 is ISO 3166-1 alpha-2 and needs PMR_VIEW_NATIONALITY; phone is the mobile number. version is the one read (banner / patient).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `version` | integer | no |  |
| `name` | [Names](#names) | no |  |
| `birthDate` | string (date, yyyy-MM-dd) | no |  |
| `sex` | string | no |  |
| `nationalityIso2` | string | no |  |
| `phone` | -]{5,20}$", message = "phone must be a phone number")
        String | no |  |

### IdentityVerificationRequest

method is the HL7 v2 table 0203 type of an identifier the patient has (NI, PRC, PPN, MB). DELETE sends only version.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `method` | string | no |  |
| `version` | integer | no |  |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### Names

| Field | Type |
|---|---|
| `en` | [HumanName](#humanname) |
| `ar` | [HumanName](#humanname) |

### HumanName

FHIR HumanName: given and family.

| Field | Type |
|---|---|
| `given` | string |
| `family` | string |
