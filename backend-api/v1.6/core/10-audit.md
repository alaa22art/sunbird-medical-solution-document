# Audit log

> API **v1.6** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Read-only audit trail of sign-ins and changes.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/audit/export`](#get-audit-export) | `AUDIT:EXPORT` | Export audit events as CSV |
| `GET` | [`/api/v1/audit`](#get-audit) | `AUDIT:READ` | List audit events |
| `GET` | [`/api/v1/audit/{id}`](#get-audit-id) | `AUDIT:READ` | Get one audit event |

## Details

<a id="get-audit-export"></a>
### Export audit events as CSV

`GET /api/v1/audit/export`

| | |
|---|---|
| Permission | `AUDIT:EXPORT` |
| Success | `200 OK` — `text/csv` file |

**Query:** same parameters as `GET /audit`.

- Same filters as `GET /audit`. Returns `text/csv` with `Content-Disposition: attachment; filename="audit-logs.csv"`.
- Download it as a blob. If the response is JSON, it is an error body.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-audit"></a>
### List audit events

`GET /api/v1/audit`

| | |
|---|---|
| Permission | `AUDIT:READ` |
| Success | `200 OK` — paged [AuditEvent](#auditevent) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Username, entity name or IP contains |
| `from` | date-time | From this time (ISO-8601) |
| `to` | date-time | Up to this time |
| `userId` | uuid | Actor |
| `actionType` | string: `LOGIN`, `LOGOUT`, `FAILED_LOGIN`, `CREATE`, `READ`, `UPDATE`, `DELETE`, `ASSIGN_ROLE`, `REVOKE_ROLE`, `GRANT_PERMISSION`, `REVOKE_PERMISSION`, `ACTIVATE`, `DEACTIVATE`, `LOCK`, `UNLOCK` |  |
| `entity` | string: `TENANT`, `BRANCH`, `USER`, `GROUP`, `ROLE`, `PERMISSION`, `MODULE`, `CONFIG`, `PATIENT`, `ENCOUNTER`, `EMR_DASHBOARD`, `ADT`, `VITALS`, `DIAGNOSIS`, `ORDER`, `RESULT`, `APPOINTMENT`, `ALLERGY`, `MEDICATION`, `FLAG` | Entity type (`entityType` also accepted) |
| `tenantId` | uuid | Only this tenant (platform admins) |
| `ip` | string | IP address |
| `sort` | string | createdAt, actionType, entityType, success. Default createdAt:desc |

- `oldValue`/`newValue` are null in the list; open one event with `GET /audit/{id}` to get them.

Response example:

```json
{
  "content": [
    {
      "auditId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "createdAt": "2026-10-26T09:30:00.000Z",
      "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "username": "sara.ali",
      "userFullName": "Sara Ali",
      "actionType": "LOGIN",
      "entityType": "TENANT",
      "entityId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "entityName": "sara.ali",
      "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "tenantName": "Al Rajhi Medical",
      "ipAddress": "10.0.0.15",
      "userAgent": "Mozilla/5.0",
      "success": false,
      "errorMessage": "string",
      "oldValue": {},
      "newValue": {},
      "failedLoginAttempts": 0,
      "accountLockedUntil": "string",
      "targetUserStatus": "ACTIVE"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1,
  "last": true
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-audit-id"></a>
### Get one audit event

`GET /api/v1/audit/{id}`

| | |
|---|---|
| Permission | `AUDIT:READ` |
| Success | `200 OK` — [AuditEvent](#auditevent) |
| Path | `id` |

- Includes `oldValue` and `newValue`.

Response example:

```json
{
  "auditId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "userFullName": "Sara Ali",
  "actionType": "LOGIN",
  "entityType": "TENANT",
  "entityId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "entityName": "sara.ali",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "ipAddress": "10.0.0.15",
  "userAgent": "Mozilla/5.0",
  "success": false,
  "errorMessage": "string",
  "oldValue": {},
  "newValue": {},
  "failedLoginAttempts": 0,
  "accountLockedUntil": "string",
  "targetUserStatus": "ACTIVE"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Audit event not found |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### AuditEvent

One audit event as returned by GET /audit and GET /audit/{id}. Every field is always present; nullable ones are serialized as null. oldValue/newValue are null on the list and the stored JSON on GET /audit/{id}. createdAt and accountLockedUntil are ISO-8601 UTC strings.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `auditId` | string | no |  |
| `createdAt` | string | no |  |
| `userId` | string | yes |  |
| `username` | string | yes |  |
| `userFullName` | string | yes |  |
| `actionType` | string: `LOGIN`, `LOGOUT`, `FAILED_LOGIN`, `CREATE`, `READ`, `UPDATE`, `DELETE`, `ASSIGN_ROLE`, `REVOKE_ROLE`, `GRANT_PERMISSION`, `REVOKE_PERMISSION`, `ACTIVATE`, `DEACTIVATE`, `LOCK`, `UNLOCK` | no |  |
| `entityType` | string: `TENANT`, `BRANCH`, `USER`, `GROUP`, `ROLE`, `PERMISSION`, `MODULE`, `CONFIG`, `PATIENT`, `ENCOUNTER`, `EMR_DASHBOARD`, `ADT`, `VITALS`, `DIAGNOSIS`, `ORDER`, `RESULT`, `APPOINTMENT`, `ALLERGY`, `MEDICATION`, `FLAG` | no |  |
| `entityId` | string | yes |  |
| `entityName` | string | yes |  |
| `tenantId` | string | yes |  |
| `tenantName` | string | yes |  |
| `ipAddress` | string | yes |  |
| `userAgent` | string | yes |  |
| `success` | boolean | no |  |
| `errorMessage` | string | yes |  |
| `oldValue` | object | yes | null on list; object on GET :id |
| `newValue` | object | yes | null on list; object on GET :id |
| `failedLoginAttempts` | integer | yes |  |
| `accountLockedUntil` | string | yes |  |
| `targetUserStatus` | string | yes |  |
