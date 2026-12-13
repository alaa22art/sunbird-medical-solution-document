# FHIR R4 (external systems only)

> API **v1.3** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

FHIR R4 over the same records: read and search Patient, Encounter, ServiceRequest, DiagnosticReport, Observation, Appointment and Condition, and apply transaction Bundles.

> **Screens do not call these endpoints.** They are for external systems (NPHIES, labs, other hospital systems) and are listed here so the frontend team knows they exist. The screens use the EMR REST endpoints.

- Content type `application/fhir+json` (plain `application/json` is also accepted).
- Errors are FHIR `OperationOutcome` resources, not the EMR envelope.
- Sign-in is the same cookie session as the rest of the API for now. How external systems will authenticate is still being decided.
- Search paging: `_count` (1–100, default 20) and `_offset`.
- Ids: `patient-<rid>`, `encounter-<rid>`, `servicerequest-<rid>`, `diagnosticreport-<rid>`, `appointment-<rid>`, `condition-<rid>`; Observation is `lab-<rid>` (result rows) or `vital-<rid>` (vitals).
- `POST /fhir/Bundle` applies a **transaction** Bundle all or nothing, in entry order, stored with `entrySource: "FHIR"`. ADT goes through `PUT Encounter/{id}` (in-progress + class IMP admits; a new ward/room/bed transfers; finished discharges; cancelled cancels the admission). `urn:uuid` references point to entries earlier in the Bundle and must match the resource type (else 422). A failing entry rolls everything back; the `OperationOutcome` names it (`issue.expression: ["Bundle.entry[2]"]`). Batch and message Bundles answer 501.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/fhir/Appointment/{id}`](#get-fhir-appointment-id) | `APPOINTMENT_MGMT_READ` | Read an Appointment |
| `GET` | [`/api/v1/fhir/Appointment`](#get-fhir-appointment) | `APPOINTMENT_MGMT_READ` | Search Appointments |
| `POST` | [`/api/v1/fhir/Bundle`](#post-fhir-bundle) | each entry needs the permission of its REST endpoint (any one of them lets the request in) | Submit a transaction Bundle |
| `GET` | [`/api/v1/fhir/metadata`](#get-fhir-metadata) | signed in | FHIR CapabilityStatement |
| `GET` | [`/api/v1/fhir/Condition/{id}`](#get-fhir-condition-id) | `DIAGNOSIS_READ` | Read a Condition |
| `GET` | [`/api/v1/fhir/Condition`](#get-fhir-condition) | `DIAGNOSIS_READ` | Search Conditions |
| `GET` | [`/api/v1/fhir/DiagnosticReport/{id}`](#get-fhir-diagnosticreport-id) | `LABORATORY_READ` or `RADIOLOGY_READ` | Read a DiagnosticReport |
| `GET` | [`/api/v1/fhir/DiagnosticReport`](#get-fhir-diagnosticreport) | `LABORATORY_READ` or `RADIOLOGY_READ` | Search DiagnosticReports |
| `GET` | [`/api/v1/fhir/Encounter/{id}`](#get-fhir-encounter-id) | `ENCOUNTER_MGMT_READ` | Read an Encounter |
| `GET` | [`/api/v1/fhir/Encounter`](#get-fhir-encounter) | `ENCOUNTER_MGMT_READ` | Search Encounters of a patient |
| `GET` | [`/api/v1/fhir/Observation/{id}`](#get-fhir-observation-id) | `LABORATORY_READ` / `RADIOLOGY_READ` for result rows, `VITALS_READ` for vitals | Read an Observation |
| `GET` | [`/api/v1/fhir/Observation`](#get-fhir-observation) | `LABORATORY_READ` / `RADIOLOGY_READ` for `category=laboratory`, `VITALS_READ` for `category=vital-signs` | Search Observations |
| `GET` | [`/api/v1/fhir/Patient/{id}`](#get-fhir-patient-id) | `PATIENT_MGMT_READ` | Read a Patient |
| `GET` | [`/api/v1/fhir/Patient`](#get-fhir-patient) | `PATIENT_MGMT_READ` | Search Patients |
| `GET` | [`/api/v1/fhir/Patient/{id}/_history`](#get-fhir-patient-id-history) | `PATIENT_MGMT_READ` | Patient version history |
| `GET` | [`/api/v1/fhir/ServiceRequest/{id}`](#get-fhir-servicerequest-id) | `LABORATORY_READ` or `RADIOLOGY_READ` | Read a ServiceRequest |
| `GET` | [`/api/v1/fhir/ServiceRequest`](#get-fhir-servicerequest) | `LABORATORY_READ` or `RADIOLOGY_READ` | Search ServiceRequests |

## Details

<a id="get-fhir-appointment-id"></a>
### Read an Appointment

`GET /api/v1/fhir/Appointment/{id}`

An appointment. id is the fhirId (appointment-<rid>). status: SCHEDULED and MODIFIED are booked, CANCELLED cancelled, NOSHOW noshow, COMPLETED fulfilled. Participants: the patient, and the provider, clinic and resource by identifier. Permission APPOINTMENT_MGMT_READ.

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "Appointment",
  "id": "appointment-600",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T10:00:00.000+00:00"
  },
  "identifier": [
    {
      "system": "urn:sunbird:appointment-id",
      "value": "APT-2026-001"
    }
  ],
  "status": "booked",
  "appointmentType": {
    "coding": [
      {
        "system": "urn:sunbird:appointment-type",
        "code": "ROUTINE"
      }
    ],
    "text": "ROUTINE"
  },
  "reasonCode": [
    {
      "text": "Follow-up"
    }
  ],
  "start": "2026-01-20T10:00:00.000+00:00",
  "end": "2026-01-20T10:30:00.000+00:00",
  "minutesDuration": 30,
  "created": "2026-01-15T10:00:00+00:00",
  "participant": [
    {
      "actor": {
        "reference": "Patient/patient-1"
      },
      "status": "accepted"
    },
    {
      "actor": {
        "identifier": {
          "system": "urn:sunbird:provider",
          "value": "DR002"
        }
      },
      "status": "accepted"
    },
    {
      "actor": {
        "identifier": {
          "system": "urn:sunbird:clinic",
          "value": "CLINIC-OPD-01"
        }
      },
      "status": "accepted"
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


<a id="get-fhir-appointment"></a>
### Search Appointments

`GET /api/v1/fhir/Appointment`

date (yyyy-MM-dd, one UTC day) and patient, both optional; _count (1-100, default 20), _offset. In start order. Permission APPOINTMENT_MGMT_READ.

| | |
|---|---|
| Permission | `APPOINTMENT_MGMT_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `date` | string | no | yyyy-MM-dd, one UTC day |
| `patient` | string | no | Patient/<id> or <id> |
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
      "url": "/api/v1/fhir/Appointment?date=2026-01-20"
    }
  ],
  "entry": [
    {
      "fullUrl": "Appointment/appointment-600",
      "resource": {
        "resourceType": "Appointment",
        "id": "appointment-600",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T10:00:00.000+00:00"
        },
        "identifier": [
          {
            "system": "urn:sunbird:appointment-id",
            "value": "APT-2026-001"
          }
        ],
        "status": "booked",
        "appointmentType": {
          "coding": [
            {
              "system": "urn:sunbird:appointment-type",
              "code": "ROUTINE"
            }
          ],
          "text": "ROUTINE"
        },
        "reasonCode": [
          {
            "text": "Follow-up"
          }
        ],
        "start": "2026-01-20T10:00:00.000+00:00",
        "end": "2026-01-20T10:30:00.000+00:00",
        "minutesDuration": 30,
        "created": "2026-01-15T10:00:00+00:00",
        "participant": [
          {
            "actor": {
              "reference": "Patient/patient-1"
            },
            "status": "accepted"
          },
          {
            "actor": {
              "identifier": {
                "system": "urn:sunbird:provider",
                "value": "DR002"
              }
            },
            "status": "accepted"
          },
          {
            "actor": {
              "identifier": {
                "system": "urn:sunbird:clinic",
                "value": "CLINIC-OPD-01"
              }
            },
            "status": "accepted"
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
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-fhir-bundle"></a>
### Submit a transaction Bundle

`POST /api/v1/fhir/Bundle`

Applies a transaction Bundle all-or-nothing, in entry order, with entrySource FHIR. POST Patient, Encounter, Condition, ServiceRequest, DiagnosticReport (its result[] are Observation entries of the same Bundle), Observation (category vital-signs) and Appointment; PUT Encounter/{id} for ADT (in-progress + class IMP admits, a new ward/room/bed transfers, finished discharges, cancelled cancels the admission) and PUT Appointment/{id} (modify, or cancel when status is cancelled; version from request.ifMatch or meta.versionId). References to entries created earlier use their fullUrl (urn:uuid:...). Each entry needs the permission of its REST endpoint (e.g. ADT_MGMT_CREATE for an admit). Success: 200 with a transaction-response Bundle (201 Created / 200 OK and location per entry). Failure: the whole Bundle is rolled back and the OperationOutcome's issue.expression names the entry (Bundle.entry[i]) with that entry's status. Batch and message Bundles, and other resources or methods, are 501.

| | |
|---|---|
| Permission | each entry needs the permission of its REST endpoint (any one of them lets the request in) |
| Success | `200 OK` — FHIR `Bundle` of type `transaction-response` (one `response` per entry) |

Request example:

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "Encounter",
        "status": "in-progress",
        "class": {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
          "code": "IMP"
        },
        "period": {
          "start": "2026-01-15T08:00:00Z"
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
        "location": [
          {
            "location": {
              "identifier": {
                "value": "WARD-A"
              }
            },
            "physicalType": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/location-physical-type",
                  "code": "wa"
                }
              ]
            }
          },
          {
            "location": {
              "identifier": {
                "value": "101"
              }
            },
            "physicalType": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/location-physical-type",
                  "code": "ro"
                }
              ]
            }
          },
          {
            "location": {
              "identifier": {
                "value": "1"
              }
            },
            "physicalType": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/location-physical-type",
                  "code": "bd"
                }
              ]
            }
          }
        ]
      },
      "request": {
        "method": "PUT",
        "url": "Encounter/encounter-200"
      }
    },
    {
      "fullUrl": "urn:uuid:5b1c0e9e-7f0a-4c55-9d1e-0a7c3d2b1f10",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                "code": "vital-signs"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "8310-5",
              "display": "Body temperature"
            }
          ]
        },
        "subject": {
          "reference": "Patient/patient-1001"
        },
        "encounter": {
          "reference": "Encounter/encounter-200"
        },
        "effectiveDateTime": "2026-01-15T08:30:00Z",
        "valueQuantity": {
          "value": 38.9,
          "unit": "Cel",
          "system": "http://unitsofmeasure.org",
          "code": "Cel"
        }
      },
      "request": {
        "method": "POST",
        "url": "Observation"
      }
    }
  ]
}
```

Response example:

```json
{
  "resourceType": "Bundle",
  "type": "transaction-response",
  "entry": [
    {
      "response": {
        "status": "200 OK",
        "location": "Encounter/encounter-200"
      }
    },
    {
      "response": {
        "status": "201 Created",
        "location": "Observation/vital-900/_history/0"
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
| 409 | `CONFLICT` | reload and show the message |
| 409 | `MRN_EXISTS` | show under the MRN field |
| 409 | `VISIT_NUMBER_EXISTS` | show under the visit number field |
| 409 | `NOT_ADMITTED` | reload; admit the patient first |
| 409 | `INVALID_STATUS_TRANSITION` | reload; offer only the allowed next statuses |
| 409 | `VERSION_CONFLICT` | reload the record, re-apply the edit, resubmit with the new version |
| 409 | `ALREADY_ADMITTED` | open the patient's active admission instead |
| 409 | `ENCOUNTER_CLOSED` | reload; show the encounter read-only |
| 409 | `PATIENT_DECEASED` | show the patient as deceased; block clinical entry |
| 409 | `ORDER_NUMBER_EXISTS` | show under the order number field |
| 409 | `APPOINTMENT_ID_EXISTS` | show under the appointment id field |
| 409 | `SLOT_TAKEN` | show the clash; offer another time or provider |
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


<a id="get-fhir-condition-id"></a>
### Read a Condition

`GET /api/v1/fhir/Condition/{id}`

A diagnosis. id is condition-<rid>. code is ICD-10; clinicalStatus active or resolved (ENTERED_IN_ERROR has verificationStatus entered-in-error); category encounter-diagnosis plus the diagnosis type (PRIMARY, SECONDARY, ...). Permission DIAGNOSIS_READ.

| | |
|---|---|
| Permission | `DIAGNOSIS_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "Condition",
  "id": "condition-800",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T10:00:00.000+00:00"
  },
  "clinicalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
        "code": "active"
      }
    ]
  },
  "verificationStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status",
        "code": "confirmed"
      }
    ]
  },
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/condition-category",
          "code": "encounter-diagnosis",
          "display": "Encounter Diagnosis"
        }
      ]
    },
    {
      "coding": [
        {
          "system": "urn:sunbird:diagnosis-type",
          "code": "PRIMARY"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://hl7.org/fhir/sid/icd-10",
        "code": "J18.9",
        "display": "Pneumonia, unspecified organism"
      }
    ],
    "text": "Pneumonia, unspecified organism"
  },
  "subject": {
    "reference": "Patient/patient-1"
  },
  "encounter": {
    "reference": "Encounter/encounter-1"
  },
  "onsetDateTime": "2026-01-14",
  "recordedDate": "2026-01-15T10:00:00+00:00",
  "asserter": {
    "identifier": {
      "system": "urn:sunbird:provider",
      "value": "DR001"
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


<a id="get-fhir-condition"></a>
### Search Conditions

`GET /api/v1/fhir/Condition`

patient and/or encounter (at least one; an encounter of another patient is 422), _count (1-100, default 20), _offset. Newest first. Permission DIAGNOSIS_READ.

| | |
|---|---|
| Permission | `DIAGNOSIS_READ` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `patient` | string | no | Patient/<id> or <id> |
| `encounter` | string | no | Encounter/<id> or <id> |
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
      "url": "/api/v1/fhir/Condition?encounter=Encounter/encounter-1"
    }
  ],
  "entry": [
    {
      "fullUrl": "Condition/condition-800",
      "resource": {
        "resourceType": "Condition",
        "id": "condition-800",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T10:00:00.000+00:00"
        },
        "clinicalStatus": {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
              "code": "active"
            }
          ]
        },
        "verificationStatus": {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status",
              "code": "confirmed"
            }
          ]
        },
        "category": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/condition-category",
                "code": "encounter-diagnosis",
                "display": "Encounter Diagnosis"
              }
            ]
          },
          {
            "coding": [
              {
                "system": "urn:sunbird:diagnosis-type",
                "code": "PRIMARY"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://hl7.org/fhir/sid/icd-10",
              "code": "J18.9",
              "display": "Pneumonia, unspecified organism"
            }
          ],
          "text": "Pneumonia, unspecified organism"
        },
        "subject": {
          "reference": "Patient/patient-1"
        },
        "encounter": {
          "reference": "Encounter/encounter-1"
        },
        "onsetDateTime": "2026-01-14",
        "recordedDate": "2026-01-15T10:00:00+00:00",
        "asserter": {
          "identifier": {
            "system": "urn:sunbird:provider",
            "value": "DR001"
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


<a id="get-fhir-diagnosticreport-id"></a>
### Read a DiagnosticReport

`GET /api/v1/fhir/DiagnosticReport/{id}`

A result. id is the fhirId (diagnosticreport-<rid>). result lists its Observations (Observation/lab-<rid>); basedOn is the order. A LAB result needs LABORATORY_READ, a RAD result RADIOLOGY_READ.

| | |
|---|---|
| Permission | `LABORATORY_READ` **or** `RADIOLOGY_READ` (any one) |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "DiagnosticReport",
  "id": "diagnosticreport-500",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T12:00:03.000+00:00"
  },
  "identifier": [
    {
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "PLAC"
          }
        ]
      },
      "system": "urn:sunbird:placer-order-number",
      "value": "ORD-2026-001"
    },
    {
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "FILL"
          }
        ]
      },
      "system": "urn:sunbird:filler-order-number",
      "value": "LAB-55821"
    }
  ],
  "basedOn": [
    {
      "reference": "ServiceRequest/servicerequest-400"
    }
  ],
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
          "code": "LAB",
          "display": "Laboratory"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "58410-2",
        "display": "CBC"
      }
    ],
    "text": "CBC"
  },
  "subject": {
    "reference": "Patient/patient-1"
  },
  "encounter": {
    "reference": "Encounter/encounter-1"
  },
  "effectiveDateTime": "2026-01-15T12:00:00+00:00",
  "issued": "2026-01-15T12:00:03.000+00:00",
  "performer": [
    {
      "identifier": {
        "system": "urn:sunbird:performing-lab",
        "value": "CENTRAL-LAB"
      }
    }
  ],
  "result": [
    {
      "reference": "Observation/lab-700",
      "display": "Potassium"
    },
    {
      "reference": "Observation/lab-701",
      "display": "Potassium"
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


<a id="get-fhir-diagnosticreport"></a>
### Search DiagnosticReports

`GET /api/v1/fhir/DiagnosticReport`

patient and/or encounter (at least one; an encounter of another patient is 422), _count (1-100, default 20), _offset. Newest first; only the categories the caller may read. Permission LABORATORY_READ or RADIOLOGY_READ.

| | |
|---|---|
| Permission | `LABORATORY_READ` **or** `RADIOLOGY_READ` (any one) |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `patient` | string | no | Patient/<id> or <id> |
| `encounter` | string | no | Encounter/<id> or <id> |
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
      "url": "/api/v1/fhir/DiagnosticReport?patient=Patient/patient-1"
    }
  ],
  "entry": [
    {
      "fullUrl": "DiagnosticReport/diagnosticreport-500",
      "resource": {
        "resourceType": "DiagnosticReport",
        "id": "diagnosticreport-500",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T12:00:03.000+00:00"
        },
        "identifier": [
          {
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "PLAC"
                }
              ]
            },
            "system": "urn:sunbird:placer-order-number",
            "value": "ORD-2026-001"
          },
          {
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "FILL"
                }
              ]
            },
            "system": "urn:sunbird:filler-order-number",
            "value": "LAB-55821"
          }
        ],
        "basedOn": [
          {
            "reference": "ServiceRequest/servicerequest-400"
          }
        ],
        "status": "final",
        "category": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
                "code": "LAB",
                "display": "Laboratory"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "58410-2",
              "display": "CBC"
            }
          ],
          "text": "CBC"
        },
        "subject": {
          "reference": "Patient/patient-1"
        },
        "encounter": {
          "reference": "Encounter/encounter-1"
        },
        "effectiveDateTime": "2026-01-15T12:00:00+00:00",
        "issued": "2026-01-15T12:00:03.000+00:00",
        "performer": [
          {
            "identifier": {
              "system": "urn:sunbird:performing-lab",
              "value": "CENTRAL-LAB"
            }
          }
        ],
        "result": [
          {
            "reference": "Observation/lab-700",
            "display": "Potassium"
          },
          {
            "reference": "Observation/lab-701",
            "display": "Potassium"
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
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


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


<a id="get-fhir-observation-id"></a>
### Read an Observation

`GET /api/v1/fhir/Observation/{id}`

id lab-<rid> is an observation of a result (LABORATORY_READ, or RADIOLOGY_READ for imaging); vital-<rid> is a vital sign (VITALS_READ). Abnormal flags are in interpretation (v3-ObservationInterpretation: N, L, H, LL, HH, A, AA; LL, HH and AA are critical).

| | |
|---|---|
| Permission | `LABORATORY_READ` / `RADIOLOGY_READ` for result rows, `VITALS_READ` for vitals |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "Observation",
  "id": "lab-701",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T12:00:03.000+00:00"
  },
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
          "code": "laboratory"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "2823-3",
        "display": "Potassium"
      }
    ],
    "text": "Potassium"
  },
  "subject": {
    "reference": "Patient/patient-1"
  },
  "encounter": {
    "reference": "Encounter/encounter-1"
  },
  "effectiveDateTime": "2026-01-15T12:00:00+00:00",
  "valueQuantity": {
    "value": 6.8,
    "unit": "mmol/L",
    "system": "http://unitsofmeasure.org",
    "code": "mmol/L"
  },
  "interpretation": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
          "code": "HH",
          "display": "Critical high"
        }
      ]
    }
  ],
  "referenceRange": [
    {
      "text": "3.5-5.1"
    }
  ],
  "derivedFrom": [
    {
      "reference": "DiagnosticReport/diagnosticreport-500"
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


<a id="get-fhir-observation"></a>
### Search Observations

`GET /api/v1/fhir/Observation`

category is required: laboratory, imaging or vital-signs (one per search). patient and/or encounter (at least one; an encounter of another patient is 422), _count (1-100, default 20), _offset. Newest first. Permission by category: LABORATORY_READ, RADIOLOGY_READ or VITALS_READ.

| | |
|---|---|
| Permission | `LABORATORY_READ` / `RADIOLOGY_READ` for `category=laboratory`, `VITALS_READ` for `category=vital-signs` |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `category` | string | no | laboratory, imaging or vital-signs (required) |
| `patient` | string | no | Patient/<id> or <id> |
| `encounter` | string | no | Encounter/<id> or <id> |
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
      "url": "/api/v1/fhir/Observation?category=laboratory&patient=Patient/patient-1"
    }
  ],
  "entry": [
    {
      "fullUrl": "Observation/lab-701",
      "resource": {
        "resourceType": "Observation",
        "id": "lab-701",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T12:00:03.000+00:00"
        },
        "status": "final",
        "category": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                "code": "laboratory"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "2823-3",
              "display": "Potassium"
            }
          ],
          "text": "Potassium"
        },
        "subject": {
          "reference": "Patient/patient-1"
        },
        "encounter": {
          "reference": "Encounter/encounter-1"
        },
        "effectiveDateTime": "2026-01-15T12:00:00+00:00",
        "valueQuantity": {
          "value": 6.8,
          "unit": "mmol/L",
          "system": "http://unitsofmeasure.org",
          "code": "mmol/L"
        },
        "interpretation": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
                "code": "HH",
                "display": "Critical high"
              }
            ]
          }
        ],
        "referenceRange": [
          {
            "text": "3.5-5.1"
          }
        ],
        "derivedFrom": [
          {
            "reference": "DiagnosticReport/diagnosticreport-500"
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


<a id="get-fhir-servicerequest-id"></a>
### Read a ServiceRequest

`GET /api/v1/fhir/ServiceRequest/{id}`

A lab or radiology order. id is the fhirId (servicerequest-<rid>). A LAB order needs LABORATORY_READ, a RAD order RADIOLOGY_READ. status: ORDERED and IN_PROGRESS are active, COMPLETED completed, CANCELLED revoked.

| | |
|---|---|
| Permission | `LABORATORY_READ` **or** `RADIOLOGY_READ` (any one) |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |
| Path | `id` |

Response example:

```json
{
  "resourceType": "ServiceRequest",
  "id": "servicerequest-400",
  "meta": {
    "versionId": "0",
    "lastUpdated": "2026-01-15T10:00:00.000+00:00"
  },
  "identifier": [
    {
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "PLAC"
          }
        ]
      },
      "system": "urn:sunbird:placer-order-number",
      "value": "ORD-2026-001"
    }
  ],
  "status": "active",
  "intent": "order",
  "category": [
    {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "108252007",
          "display": "Laboratory procedure"
        }
      ]
    }
  ],
  "priority": "routine",
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "58410-2",
        "display": "CBC"
      }
    ],
    "text": "CBC"
  },
  "orderDetail": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0487",
          "code": "BLD"
        }
      ]
    }
  ],
  "subject": {
    "reference": "Patient/patient-1"
  },
  "encounter": {
    "reference": "Encounter/encounter-1"
  },
  "authoredOn": "2026-01-15T10:00:00+00:00",
  "requester": {
    "identifier": {
      "system": "urn:sunbird:provider",
      "value": "DR001"
    }
  },
  "note": [
    {
      "text": "Fever for 3 days"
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


<a id="get-fhir-servicerequest"></a>
### Search ServiceRequests

`GET /api/v1/fhir/ServiceRequest`

patient and/or encounter (at least one; an encounter of another patient is 422), _count (1-100, default 20), _offset. Newest first; only the categories the caller may read. Permission LABORATORY_READ or RADIOLOGY_READ.

| | |
|---|---|
| Permission | `LABORATORY_READ` **or** `RADIOLOGY_READ` (any one) |
| Success | `200 OK` — FHIR JSON (`application/fhir+json`) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `patient` | string | no | Patient/<id> or <id> |
| `encounter` | string | no | Encounter/<id> or <id> |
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
      "url": "/api/v1/fhir/ServiceRequest?encounter=Encounter/encounter-1"
    }
  ],
  "entry": [
    {
      "fullUrl": "ServiceRequest/servicerequest-400",
      "resource": {
        "resourceType": "ServiceRequest",
        "id": "servicerequest-400",
        "meta": {
          "versionId": "0",
          "lastUpdated": "2026-01-15T10:00:00.000+00:00"
        },
        "identifier": [
          {
            "type": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                  "code": "PLAC"
                }
              ]
            },
            "system": "urn:sunbird:placer-order-number",
            "value": "ORD-2026-001"
          }
        ],
        "status": "active",
        "intent": "order",
        "category": [
          {
            "coding": [
              {
                "system": "http://snomed.info/sct",
                "code": "108252007",
                "display": "Laboratory procedure"
              }
            ]
          }
        ],
        "priority": "routine",
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "58410-2",
              "display": "CBC"
            }
          ],
          "text": "CBC"
        },
        "orderDetail": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/v2-0487",
                "code": "BLD"
              }
            ]
          }
        ],
        "subject": {
          "reference": "Patient/patient-1"
        },
        "encounter": {
          "reference": "Encounter/encounter-1"
        },
        "authoredOn": "2026-01-15T10:00:00+00:00",
        "requester": {
          "identifier": {
            "system": "urn:sunbird:provider",
            "value": "DR001"
          }
        },
        "note": [
          {
            "text": "Fever for 3 days"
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
| 404 | `NOT_FOUND` | show 'not found' (also for another tenant's record) |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |
