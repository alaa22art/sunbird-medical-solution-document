# EMR — Patients

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Register, find, search and update patients, and read a patient's change history. Records belong to the signed-in user's tenant; another tenant's patient answers 404.

**Codes used in patient fields:** `gender` is `M`, `F`, `U` (unknown) or `O` (other). `rid` is the patient's id in this API (a number); `fhirId` is the id external systems use (`patient-<rid>`). **`nationality` is `null`** (and left out of the change log) unless the caller has `PMR_VIEW_NATIONALITY` (RECEPTIONIST, TENANT_ADMIN) or is a platform admin; writing it is unchanged.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/emr/patients`](#post-emr-patients) | `PATIENT_MGMT_CREATE` | Register a patient |
| `GET` | [`/api/v1/emr/patients/mrn/{mrn}`](#get-emr-patients-mrn-mrn) | `PATIENT_MGMT_READ` | Get a patient by MRN |
| `GET` | [`/api/v1/emr/patients/{rid}`](#get-emr-patients-rid) | `PATIENT_MGMT_READ` | Get a patient by rid |
| `GET` | [`/api/v1/emr/patients/search`](#get-emr-patients-search) | `PATIENT_MGMT_READ` | Search patients |
| `PUT` | [`/api/v1/emr/patients/{rid}`](#put-emr-patients-rid) | `PATIENT_MGMT_UPDATE` | Update patient demographics |
| `GET` | [`/api/v1/emr/patients/{rid}/log`](#get-emr-patients-rid-log) | `PATIENT_MGMT_READ` | Patient change history |

## Details

<a id="post-emr-patients"></a>
### Register a patient

`POST /api/v1/emr/patients`

Creates a patient (entrySource MANUAL). The MRN is checked first with emr.sp_emr_mrn_check; MRNs are unique per tenant. contact and identifiers are optional.

| | |
|---|---|
| Permission | `PATIENT_MGMT_CREATE` |
| Success | `201 Created` — envelope → `data`: [PatientCreatedResponse](#patientcreatedresponse) |
| Request body | [PatientCreateRequest](#patientcreaterequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "mrn": "MRN-2026-00011",
  "firstName": "Layla",
  "middleName": "Saleh",
  "lastName": "Al-Harbi",
  "firstNameAr": "ليلى",
  "lastNameAr": "الحربي",
  "dateOfBirth": "1990-04-12",
  "gender": "F",
  "nationalId": "1078901234",
  "nationalIdType": "NID",
  "maritalStatus": "M",
  "nationality": "SAU",
  "bloodType": "A+",
  "language": "AR",
  "isVip": false,
  "contact": {
    "phoneMobile": "0501112233",
    "email": "layla.harbi@email.sa",
    "addressLine1": "Olaya Street, Building 7",
    "city": "Riyadh",
    "region": "Riyadh Region",
    "postalCode": "12211",
    "country": "SAU",
    "emergencyName": "Faisal Al-Harbi",
    "emergencyRelation": "Husband",
    "emergencyPhone": "0504445566"
  },
  "identifiers": [
    {
      "idType": "INSURANCE",
      "idValue": "INS-2026-7788",
      "issuingCountry": "SAU",
      "expiryDate": "2027-12-31",
      "isPrimary": false
    }
  ]
}
```

Response example:

```json
{
  "success": true,
  "code": 201,
  "message": "Created",
  "data": {
    "rid": 11,
    "mrn": "MRN-2026-00011",
    "fullName": "Layla Al-Harbi",
    "fhirId": "patient-11",
    "version": 0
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
| 409 | `MRN_EXISTS` | show under the MRN field |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-patients-mrn-mrn"></a>
### Get a patient by MRN

`GET /api/v1/emr/patients/mrn/{mrn}`

Full patient with contact and identifiers. version is what the next PUT must send.

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: [PatientResponse](#patientresponse) |
| Path | `mrn` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 11,
    "fhirId": "patient-11",
    "mrn": "MRN-2026-00011",
    "firstName": "Layla",
    "middleName": "Saleh",
    "lastName": "Al-Harbi",
    "firstNameAr": "ليلى",
    "lastNameAr": "الحربي",
    "fullName": "Layla Al-Harbi",
    "name": {
      "en": "Layla Al-Harbi",
      "ar": "ليلى الحربي"
    },
    "dateOfBirth": "1990-04-12",
    "gender": "F",
    "nationalId": "1078901234",
    "nationalIdType": "NID",
    "maritalStatus": "M",
    "nationality": "SAU",
    "religion": null,
    "bloodType": "A+",
    "language": "AR",
    "isVip": false,
    "isActive": true,
    "isDeceased": false,
    "deceasedDatetime": null,
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": null,
    "contact": {
      "rid": 4,
      "phoneMobile": "0501112233",
      "phoneHome": null,
      "phoneWork": null,
      "email": "layla.harbi@email.sa",
      "addressLine1": "Olaya Street, Building 7",
      "addressLine2": null,
      "city": "Riyadh",
      "region": "Riyadh Region",
      "postalCode": "12211",
      "country": "SAU",
      "emergencyName": "Faisal Al-Harbi",
      "emergencyRelation": "Husband",
      "emergencyPhone": "0504445566"
    },
    "identifiers": [
      {
        "rid": 7,
        "idType": "INSURANCE",
        "idValue": "INS-2026-7788",
        "issuingCountry": "SAU",
        "expiryDate": "2027-12-31",
        "isPrimary": false
      }
    ]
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
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


<a id="get-emr-patients-rid"></a>
### Get a patient by rid

`GET /api/v1/emr/patients/{rid}`

Full patient with contact and identifiers, the same body PUT returns. version is what the next PUT must send. Another tenant's patient is 404.

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: [PatientResponse](#patientresponse) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 11,
    "fhirId": "patient-11",
    "mrn": "MRN-2026-00011",
    "firstName": "Layla",
    "middleName": "Saleh",
    "lastName": "Al-Harbi",
    "firstNameAr": "ليلى",
    "lastNameAr": "الحربي",
    "fullName": "Layla Al-Harbi",
    "name": {
      "en": "Layla Al-Harbi",
      "ar": "ليلى الحربي"
    },
    "dateOfBirth": "1990-04-12",
    "gender": "F",
    "nationalId": "1078901234",
    "nationalIdType": "NID",
    "maritalStatus": "M",
    "nationality": "SAU",
    "religion": null,
    "bloodType": "A+",
    "language": "AR",
    "isVip": false,
    "isActive": true,
    "isDeceased": false,
    "deceasedDatetime": null,
    "entrySource": "MANUAL",
    "version": 0,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": null,
    "contact": {
      "rid": 4,
      "phoneMobile": "0501112233",
      "phoneHome": null,
      "phoneWork": null,
      "email": "layla.harbi@email.sa",
      "addressLine1": "Olaya Street, Building 7",
      "addressLine2": null,
      "city": "Riyadh",
      "region": "Riyadh Region",
      "postalCode": "12211",
      "country": "SAU",
      "emergencyName": "Faisal Al-Harbi",
      "emergencyRelation": "Husband",
      "emergencyPhone": "0504445566"
    },
    "identifiers": [
      {
        "rid": 7,
        "idType": "INSURANCE",
        "idValue": "INS-2026-7788",
        "issuingCountry": "SAU",
        "expiryDate": "2027-12-31",
        "isPrimary": false
      }
    ]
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


<a id="get-emr-patients-search"></a>
### Search patients

`GET /api/v1/emr/patients/search`

q matches MRN, English or Arabic name, or national id (case-insensitive, contains). Without q, lists all patients. Newest first. Paged: page is 0-based, size 1-100 (default 20).

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: paged [PatientSummaryResponse](#patientsummaryresponse) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `q` | string | no | Search text |
| `page` | integer | no | 0-based page |
| `size` | integer | no | Page size, 1-100, default 20 |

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
        "rid": 1,
        "fhirId": "patient-1",
        "mrn": "MRN-2026-00001",
        "firstName": "Ahmed",
        "lastName": "Al-Rashidi",
        "firstNameAr": "أحمد",
        "lastNameAr": "الرشيدي",
        "fullName": "Ahmed Al-Rashidi",
        "name": {
          "en": "Ahmed Al-Rashidi",
          "ar": "أحمد الرشيدي"
        },
        "dateOfBirth": "1980-03-15",
        "gender": "M",
        "nationalId": "1012345678",
        "isVip": false,
        "isActive": true,
        "isDeceased": false,
        "deceasedDatetime": null,
        "version": 0
      }
    ],
    "page": 0,
    "size": 20,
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
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="put-emr-patients-rid"></a>
### Update patient demographics

`PUT /api/v1/emr/patients/{rid}`

Send version from the last read. Fields left out keep their value; an empty string clears an optional field; mrn cannot change; contact replaces the whole contact block. Writes a MANUAL_UPDATE row to the patient log. Returns the updated patient with its new version.

| | |
|---|---|
| Permission | `PATIENT_MGMT_UPDATE` |
| Success | `200 OK` — envelope → `data`: [PatientResponse](#patientresponse) |
| Request body | [PatientUpdateRequest](#patientupdaterequest) |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "version": 0,
  "bloodType": "A-",
  "contact": {
    "phoneMobile": "0501112233",
    "email": "layla.h@email.sa",
    "addressLine1": "Olaya Street, Building 7",
    "city": "Riyadh",
    "region": "Riyadh Region",
    "postalCode": "12211",
    "country": "SAU",
    "emergencyName": "Faisal Al-Harbi",
    "emergencyRelation": "Husband",
    "emergencyPhone": "0504445566"
  }
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "rid": 11,
    "fhirId": "patient-11",
    "mrn": "MRN-2026-00011",
    "firstName": "Layla",
    "middleName": "Saleh",
    "lastName": "Al-Harbi",
    "firstNameAr": "ليلى",
    "lastNameAr": "الحربي",
    "fullName": "Layla Al-Harbi",
    "name": {
      "en": "Layla Al-Harbi",
      "ar": "ليلى الحربي"
    },
    "dateOfBirth": "1990-04-12",
    "gender": "F",
    "nationalId": "1078901234",
    "nationalIdType": "NID",
    "maritalStatus": "M",
    "nationality": "SAU",
    "religion": null,
    "bloodType": "A-",
    "language": "AR",
    "isVip": false,
    "isActive": true,
    "isDeceased": false,
    "deceasedDatetime": null,
    "entrySource": "MANUAL",
    "version": 1,
    "createdAt": "2026-01-15T09:32:00Z",
    "updatedAt": "2026-01-15T10:05:00Z",
    "contact": {
      "rid": 4,
      "phoneMobile": "0501112233",
      "phoneHome": null,
      "phoneWork": null,
      "email": "layla.h@email.sa",
      "addressLine1": "Olaya Street, Building 7",
      "addressLine2": null,
      "city": "Riyadh",
      "region": "Riyadh Region",
      "postalCode": "12211",
      "country": "SAU",
      "emergencyName": "Faisal Al-Harbi",
      "emergencyRelation": "Husband",
      "emergencyPhone": "0504445566"
    },
    "identifiers": [
      {
        "rid": 7,
        "idType": "INSURANCE",
        "idValue": "INS-2026-7788",
        "issuingCountry": "SAU",
        "expiryDate": "2027-12-31",
        "isPrimary": false
      }
    ]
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
| 409 | `VERSION_CONFLICT` | reload the record, re-apply the edit, resubmit with the new version |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-emr-patients-rid-log"></a>
### Patient change history

`GET /api/v1/emr/patients/{rid}/log`

Rows of emr_patient_log, newest first. oldValues/newValues hold the changed columns (snake_case column names); MANUAL_CREATE has only newValues.

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — envelope → `data`: [ChangeLogResponse](#changelogresponse)[] |
| Path | `rid` |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": [
    {
      "rid": 32,
      "eventType": "MANUAL_UPDATE",
      "eventDatetime": "2026-01-15T10:05:00Z",
      "oldValues": {
        "blood_type": "A+",
        "contact.email": "layla.harbi@email.sa"
      },
      "newValues": {
        "blood_type": "A-",
        "contact.email": "layla.h@email.sa"
      },
      "changedBy": "7c9e6679-7425-40de-944b-e07fc1f90ae7"
    },
    {
      "rid": 31,
      "eventType": "MANUAL_CREATE",
      "eventDatetime": "2026-01-15T09:32:00Z",
      "oldValues": null,
      "newValues": {
        "mrn": "MRN-2026-00011",
        "first_name": "Layla",
        "last_name": "Al-Harbi",
        "date_of_birth": "1990-04-12",
        "gender": "F"
      },
      "changedBy": "7c9e6679-7425-40de-944b-e07fc1f90ae7"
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
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### PatientCreatedResponse

{ rid, mrn, fullName } plus fhirId and version.

| Field | Type |
|---|---|
| `rid` | integer |
| `mrn` | string |
| `fullName` | string |
| `fhirId` | string |
| `version` | integer |

### PatientCreateRequest

entrySource is accepted and ignored: everything created through REST is MANUAL. Unknown keys (tenantId, ...) are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `mrn` | string | **yes** | length ≤ 20 |
| `firstName` | string | **yes** | length ≤ 100 |
| `middleName` | string | no | length ≤ 100 |
| `lastName` | string | **yes** | length ≤ 100 |
| `firstNameAr` | string | no | length ≤ 100 |
| `lastNameAr` | string | no | length ≤ 100 |
| `dateOfBirth` | string (date, yyyy-MM-dd) | **yes** | in the past |
| `gender` | string | **yes** | gender must be one of M, F, U, O |
| `nationalId` | string | no | length ≤ 20 |
| `nationalIdType` | string | no | length ≤ 10 |
| `maritalStatus` | string | no | length ≤ 2 |
| `nationality` | string | no | length ≤ 10 |
| `religion` | string | no | length ≤ 50 |
| `bloodType` | string | no | length ≤ 5 |
| `language` | string | no | length ≤ 10 |
| `isVip` | boolean | no |  |
| `contact` | [PatientContactRequest](#patientcontactrequest) | no |  |
| `identifiers` | [PatientIdentifierRequest](#patientidentifierrequest)[] | no |  |

### PatientResponse

Full patient (GET by MRN, PUT). Names come as separate fields (API document) and as name: { en, ar } for bilingual screens. version is what the next PUT must send.

| Field | Type |
|---|---|
| `rid` | integer |
| `fhirId` | string |
| `mrn` | string |
| `firstName` | string |
| `middleName` | string |
| `lastName` | string |
| `firstNameAr` | string |
| `lastNameAr` | string |
| `fullName` | string |
| `name` | [LocalizedText](#localizedtext) |
| `dateOfBirth` | string (date, yyyy-MM-dd) |
| `gender` | string |
| `nationalId` | string |
| `nationalIdType` | string |
| `maritalStatus` | string |
| `nationality` | string |
| `religion` | string |
| `bloodType` | string |
| `language` | string |
| `isVip` | boolean |
| `isActive` | boolean |
| `isDeceased` | boolean |
| `deceasedDatetime` | string (date-time, UTC) |
| `entrySource` | string |
| `version` | integer |
| `createdAt` | string (date-time, UTC) |
| `updatedAt` | string (date-time, UTC) |
| `contact` | [PatientContactResponse](#patientcontactresponse) |
| `identifiers` | [PatientIdentifierResponse](#patientidentifierresponse)[] |

### PatientSummaryResponse

One row of the patient search table.

| Field | Type |
|---|---|
| `rid` | integer |
| `fhirId` | string |
| `mrn` | string |
| `firstName` | string |
| `lastName` | string |
| `firstNameAr` | string |
| `lastNameAr` | string |
| `fullName` | string |
| `name` | [LocalizedText](#localizedtext) |
| `dateOfBirth` | string (date, yyyy-MM-dd) |
| `gender` | string |
| `nationalId` | string |
| `isVip` | boolean |
| `isActive` | boolean |
| `isDeceased` | boolean |
| `deceasedDatetime` | string (date-time, UTC) |
| `version` | integer |

### PatientUpdateRequest

version is required (optimistic locking). Fields left out (or null) keep their value; an empty string clears an optional field. mrn cannot be changed. contact, when sent, replaces the whole contact block. updatedBy / entrySource from the API document are ignored (the actor comes from the cookie).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `version` | integer | **yes** |  |
| `firstName` | string | no | length 1–100 |
| `middleName` | string | no | length ≤ 100 |
| `lastName` | string | no | length 1–100 |
| `firstNameAr` | string | no | length ≤ 100 |
| `lastNameAr` | string | no | length ≤ 100 |
| `dateOfBirth` | string (date, yyyy-MM-dd) | no | in the past |
| `gender` | string | no | gender must be one of M, F, U, O |
| `nationalId` | string | no | length ≤ 20 |
| `nationalIdType` | string | no | length ≤ 10 |
| `maritalStatus` | string | no | length ≤ 2 |
| `nationality` | string | no | length ≤ 10 |
| `nationalityIso2` | string | no | nationalityIso2 must be an ISO 3166-1 alpha-2 code; ISO 3166-1 alpha-2; written only by users with PMR_VIEW_NATIONALITY (403 otherwise). |
| `religion` | string | no | length ≤ 50 |
| `bloodType` | string | no | length ≤ 5 |
| `language` | string | no | length ≤ 10 |
| `isVip` | boolean | no |  |
| `isActive` | boolean | no |  |
| `contact` | [PatientContactRequest](#patientcontactrequest) | no |  |

### ChangeLogResponse

One row of a change history (emr_patient_log, emr_encounter_log). oldValues / newValues hold the changed columns only, keyed by database column name (snake_case), or null.

| Field | Type |
|---|---|
| `rid` | integer |
| `eventType` | string |
| `eventDatetime` | string (date-time, UTC) |
| `oldValues` | object |
| `newValues` | object |
| `changedBy` | string (uuid) |

### PatientContactRequest

Patient contact block (emr_patient_contact). Sent as a whole: missing fields are cleared.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `phoneMobile` | string | no | length ≤ 20 |
| `phoneHome` | string | no | length ≤ 20 |
| `phoneWork` | string | no | length ≤ 20 |
| `email` | string | no | email address; length ≤ 150 |
| `addressLine1` | string | no | length ≤ 200 |
| `addressLine2` | string | no | length ≤ 200 |
| `city` | string | no | length ≤ 100 |
| `region` | string | no | length ≤ 100 |
| `postalCode` | string | no | length ≤ 20 |
| `country` | string | no | length ≤ 10 |
| `emergencyName` | string | no | length ≤ 200 |
| `emergencyRelation` | string | no | length ≤ 50 |
| `emergencyPhone` | string | no | length ≤ 20 |

### PatientIdentifierRequest

An extra patient identifier (emr_patient_identifier), e.g. IQAMA, PASSPORT, INSURANCE.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `idType` | string | **yes** | length ≤ 30 |
| `idValue` | string | **yes** | length ≤ 100 |
| `issuingCountry` | string | no | length ≤ 10 |
| `expiryDate` | string (date, yyyy-MM-dd) | no |  |
| `isPrimary` | boolean | no |  |

### LocalizedText

A text in both UI languages: { en, ar }. Either may be null when not recorded.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### PatientContactResponse

| Field | Type |
|---|---|
| `rid` | integer |
| `phoneMobile` | string |
| `phoneHome` | string |
| `phoneWork` | string |
| `email` | string |
| `addressLine1` | string |
| `addressLine2` | string |
| `city` | string |
| `region` | string |
| `postalCode` | string |
| `country` | string |
| `emergencyName` | string |
| `emergencyRelation` | string |
| `emergencyPhone` | string |

### PatientIdentifierResponse

| Field | Type |
|---|---|
| `rid` | integer |
| `idType` | string |
| `idValue` | string |
| `issuingCountry` | string |
| `expiryDate` | string (date, yyyy-MM-dd) |
| `isPrimary` | boolean |
