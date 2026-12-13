# FHIR R4 (external systems only)

> API **v1.2** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Read-only FHIR R4 API over the same patients and encounters, plus a Bundle endpoint that validates input. Unchanged since v1.1.

> **Screens do not call these endpoints.** They are for external systems (NPHIES, labs, other hospital systems) and are listed here so the frontend team knows they exist. The screens use the EMR REST endpoints.

- Content type `application/fhir+json` (plain `application/json` is also accepted).
- Errors are FHIR `OperationOutcome` resources, not the EMR envelope.
- Sign-in is the same cookie session as the rest of the API for now. How external systems will authenticate is still being decided.
- Search paging: `_count` (1–100, default 20) and `_offset`.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/fhir/Bundle`](#post-fhir-bundle) | `PATIENT_MGMT_CREATE` | Submit a Bundle (scaffold) |
| `GET` | [`/api/v1/fhir/metadata`](#get-fhir-metadata) | signed in | FHIR CapabilityStatement |
| `GET` | [`/api/v1/fhir/Encounter/{id}`](#get-fhir-encounter-id) | `ENCOUNTER_MGMT_READ` | Read an Encounter |
| `GET` | [`/api/v1/fhir/Encounter`](#get-fhir-encounter) | `ENCOUNTER_MGMT_READ` | Search Encounters of a patient |
| `GET` | [`/api/v1/fhir/Patient/{id}`](#get-fhir-patient-id) | `PATIENT_MGMT_READ` | Read a Patient |
| `GET` | [`/api/v1/fhir/Patient`](#get-fhir-patient) | `PATIENT_MGMT_READ` | Search Patients |
| `GET` | [`/api/v1/fhir/Patient/{id}/_history`](#get-fhir-patient-id-history) | `PATIENT_MGMT_READ` | Patient version history |

## Details

<a id="post-fhir-bundle"></a>
### Submit a Bundle (scaffold)

`POST /api/v1/fhir/Bundle`

Parses and validates a transaction, batch or message Bundle. 400 OperationOutcome when it is invalid; otherwise 501 OperationOutcome: processing (ADT routing) arrives in sprint 2. Permission PATIENT_MGMT_CREATE.

| | |
|---|---|
| Permission | `PATIENT_MGMT_CREATE` |
| Success | `—` — none yet: a valid Bundle answers `501` `OperationOutcome` (processing comes in EMR sprint 2); an invalid one answers `400` |

Request example:

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "Patient",
        "identifier": [
          {
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "MR"
                }
              ]
            },
            "system": "http://rmc.sa/fhir/identifier/mrn",
            "value": "MRN-2026-00012"
          }
        ],
        "name": [
          {
            "family": "Al-Dossari",
            "given": [
              "Nora"
            ]
          }
        ],
        "gender": "female",
        "birthDate": "1999-02-03"
      },
      "request": {
        "method": "POST",
        "url": "Patient"
      }
    }
  ]
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |
| 501 | `NOT_IMPLEMENTED` | not available yet |


<a id="get-fhir-metadata"></a>
### FHIR CapabilityStatement

`GET /api/v1/fhir/metadata`

Lists the resources, interactions and search parameters that exist. Any signed-in user. Errors are OperationOutcome resources.

| | |
|---|---|
| Permission | Any signed-in user |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

Response example:

```json
{
  "resourceType": "CapabilityStatement",
  "status": "active",
  "date": "2026-01-15T09:32:00Z",
  "name": "SunbirdEmrFhirServer",
  "title": "Sunbird EMR FHIR R4 API",
  "kind": "instance",
  "software": {
    "name": "Sunbird Core X",
    "version": "EMR sprint 1"
  },
  "fhirVersion": "4.0.1",
  "format": [
    "application/fhir+json",
    "json"
  ],
  "rest": [
    {
      "mode": "server",
      "resource": [
        {
          "type": "Patient",
          "interaction": [
            {
              "code": "read"
            },
            {
              "code": "search-type"
            },
            {
              "code": "history-instance"
            }
          ],
          "searchParam": [
            {
              "name": "identifier",
              "type": "token"
            },
            {
              "name": "name",
              "type": "string"
            },
            {
              "name": "birthdate",
              "type": "date"
            }
          ]
        },
        {
          "type": "Encounter",
          "interaction": [
            {
              "code": "read"
            },
            {
              "code": "search-type"
            }
          ],
          "searchParam": [
            {
              "name": "patient",
              "type": "reference"
            }
          ]
        }
      ],
      "interaction": [
        {
          "code": "transaction"
        }
      ]
    }
  ]
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |


<a id="get-fhir-encounter-id"></a>
### Read an Encounter

`GET /api/v1/fhir/Encounter/{id}`

id is the FHIR id (e.g. encounter-1). Permission ENCOUNTER_MGMT_READ.

| | |
|---|---|
| Permission | `ENCOUNTER_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "Encounter",
  "id": "encounter-1",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T09:32:00Z"
  },
  "identifier": [
    {
      "use": "official",
      "system": "urn:sunbird:visit-number",
      "value": "VIS-2026-00001"
    }
  ],
  "status": "in-progress",
  "class": {
    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code": "IMP"
  },
  "subject": {
    "reference": "Patient/patient-1",
    "identifier": {
      "system": "http://rmc.sa/fhir/identifier/mrn",
      "value": "MRN-2026-00001"
    }
  },
  "participant": [
    {
      "type": [
        {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
              "code": "ATND"
            }
          ]
        }
      ],
      "individual": {
        "identifier": {
          "system": "urn:sunbird:provider",
          "value": "DR001"
        }
      }
    }
  ],
  "period": {
    "start": "2026-01-14T08:00:00Z"
  },
  "reasonCode": [
    {
      "coding": [
        {
          "system": "http://hl7.org/fhir/sid/icd-10",
          "code": "J18.9"
        }
      ]
    }
  ],
  "serviceProvider": {
    "identifier": {
      "system": "urn:sunbird:facility",
      "value": "RMC"
    }
  }
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


<a id="get-fhir-encounter"></a>
### Search Encounters of a patient

`GET /api/v1/fhir/Encounter`

patient=Patient/<id> (required), _count, _offset. Newest first. Permission ENCOUNTER_MGMT_READ.

| | |
|---|---|
| Permission | `ENCOUNTER_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `patient` | string | no |  |
| `_count` | integer | no |  |
| `_offset` | integer | no |  |

Response example:

```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 1,
  "link": [
    {
      "relation": "self",
      "url": "/api/v1/fhir/Encounter?patient=Patient/patient-1"
    }
  ],
  "entry": [
    {
      "fullUrl": "Encounter/encounter-1",
      "resource": {
        "resourceType": "Encounter",
        "id": "encounter-1",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T09:32:00Z"
        },
        "identifier": [
          {
            "use": "official",
            "system": "urn:sunbird:visit-number",
            "value": "VIS-2026-00001"
          }
        ],
        "status": "in-progress",
        "class": {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
          "code": "IMP"
        },
        "subject": {
          "reference": "Patient/patient-1",
          "identifier": {
            "system": "http://rmc.sa/fhir/identifier/mrn",
            "value": "MRN-2026-00001"
          }
        },
        "participant": [
          {
            "type": [
              {
                "coding": [
                  {
                    "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
                    "code": "ATND"
                  }
                ]
              }
            ],
            "individual": {
              "identifier": {
                "system": "urn:sunbird:provider",
                "value": "DR001"
              }
            }
          }
        ],
        "period": {
          "start": "2026-01-14T08:00:00Z"
        },
        "reasonCode": [
          {
            "coding": [
              {
                "system": "http://hl7.org/fhir/sid/icd-10",
                "code": "J18.9"
              }
            ]
          }
        ],
        "serviceProvider": {
          "identifier": {
            "system": "urn:sunbird:facility",
            "value": "RMC"
          }
        }
      },
      "search": {
        "mode": "match"
      }
    }
  ]
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-fhir-patient-id"></a>
### Read a Patient

`GET /api/v1/fhir/Patient/{id}`

id is the FHIR id (e.g. patient-1). Permission PATIENT_MGMT_READ. 404 OperationOutcome for an unknown id or another tenant's patient.

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "Patient",
  "id": "patient-1",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T09:32:00Z"
  },
  "identifier": [
    {
      "use": "official",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "MR"
          }
        ]
      },
      "system": "http://rmc.sa/fhir/identifier/mrn",
      "value": "MRN-2026-00001"
    },
    {
      "use": "official",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "NI"
          }
        ]
      },
      "system": "urn:sunbird:identifier:NID",
      "value": "1012345678"
    }
  ],
  "active": true,
  "name": [
    {
      "use": "official",
      "text": "Ahmed Al-Rashidi",
      "family": "Al-Rashidi",
      "given": [
        "Ahmed",
        "Khalid"
      ]
    },
    {
      "extension": [
        {
          "url": "http://hl7.org/fhir/StructureDefinition/language",
          "valueCode": "ar"
        }
      ],
      "use": "official",
      "family": "الرشيدي",
      "given": [
        "أحمد"
      ]
    }
  ],
  "gender": "male",
  "birthDate": "1980-03-15",
  "maritalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/v3-MaritalStatus",
        "code": "M"
      }
    ]
  },
  "communication": [
    {
      "language": {
        "coding": [
          {
            "system": "urn:ietf:bcp:47",
            "code": "ar"
          }
        ]
      }
    }
  ]
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |


<a id="get-fhir-patient"></a>
### Search Patients

`GET /api/v1/fhir/Patient`

Parameters identifier, name, birthdate, _count (1-100, default 20), _offset. Returns a searchset Bundle. Permission PATIENT_MGMT_READ.

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `identifier` | string | no |  |
| `name` | string | no |  |
| `birthdate` | string | no |  |
| `_count` | integer | no |  |
| `_offset` | integer | no |  |

Response example:

```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 1,
  "link": [
    {
      "relation": "self",
      "url": "/api/v1/fhir/Patient?identifier=MRN-2026-00001"
    }
  ],
  "entry": [
    {
      "fullUrl": "Patient/patient-1",
      "resource": {
        "resourceType": "Patient",
        "id": "patient-1",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T09:32:00Z"
        },
        "identifier": [
          {
            "use": "official",
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "MR"
                }
              ]
            },
            "system": "http://rmc.sa/fhir/identifier/mrn",
            "value": "MRN-2026-00001"
          },
          {
            "use": "official",
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "NI"
                }
              ]
            },
            "system": "urn:sunbird:identifier:NID",
            "value": "1012345678"
          }
        ],
        "active": true,
        "name": [
          {
            "use": "official",
            "text": "Ahmed Al-Rashidi",
            "family": "Al-Rashidi",
            "given": [
              "Ahmed",
              "Khalid"
            ]
          },
          {
            "extension": [
              {
                "url": "http://hl7.org/fhir/StructureDefinition/language",
                "valueCode": "ar"
              }
            ],
            "use": "official",
            "family": "الرشيدي",
            "given": [
              "أحمد"
            ]
          }
        ],
        "gender": "male",
        "birthDate": "1980-03-15",
        "maritalStatus": {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v3-MaritalStatus",
              "code": "M"
            }
          ]
        },
        "communication": [
          {
            "language": {
              "coding": [
                {
                  "system": "urn:ietf:bcp:47",
                  "code": "ar"
                }
              ]
            }
          }
        ]
      },
      "search": {
        "mode": "match"
      }
    }
  ]
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="get-fhir-patient-id-history"></a>
### Patient version history

`GET /api/v1/fhir/Patient/{id}/_history`

history Bundle from emr_fhir_resource_log, newest first. Permission PATIENT_MGMT_READ.

| | |
|---|---|
| Permission | `PATIENT_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "Bundle",
  "type": "history",
  "total": 1,
  "entry": [
    {
      "fullUrl": "Patient/patient-1",
      "resource": {
        "resourceType": "Patient",
        "id": "patient-1",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T09:32:00Z"
        },
        "identifier": [
          {
            "use": "official",
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "MR"
                }
              ]
            },
            "system": "http://rmc.sa/fhir/identifier/mrn",
            "value": "MRN-2026-00001"
          },
          {
            "use": "official",
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "NI"
                }
              ]
            },
            "system": "urn:sunbird:identifier:NID",
            "value": "1012345678"
          }
        ],
        "active": true,
        "name": [
          {
            "use": "official",
            "text": "Ahmed Al-Rashidi",
            "family": "Al-Rashidi",
            "given": [
              "Ahmed",
              "Khalid"
            ]
          },
          {
            "extension": [
              {
                "url": "http://hl7.org/fhir/StructureDefinition/language",
                "valueCode": "ar"
              }
            ],
            "use": "official",
            "family": "الرشيدي",
            "given": [
              "أحمد"
            ]
          }
        ],
        "gender": "male",
        "birthDate": "1980-03-15",
        "maritalStatus": {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v3-MaritalStatus",
              "code": "M"
            }
          ]
        },
        "communication": [
          {
            "language": {
              "coding": [
                {
                  "system": "urn:ietf:bcp:47",
                  "code": "ar"
                }
              ]
            }
          }
        ]
      },
      "request": {
        "method": "POST",
        "url": "Patient"
      },
      "response": {
        "status": "201 Created"
      }
    }
  ]
}
```

**Errors** (FHIR `OperationOutcome`)

| HTTP | errorCode | UI action |
|---|---|---|
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
