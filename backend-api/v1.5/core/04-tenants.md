# Tenants

> API **v1.5** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Tenants (hospitals, clinics, labs, ...) and their configuration.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/tenants`](#get-tenants) | `TENANT:READ` | List tenants |
| `GET` | [`/api/v1/tenants/{id}`](#get-tenants-id) | `TENANT:READ` | Get a tenant |
| `POST` | [`/api/v1/tenants`](#post-tenants) | `TENANT:CREATE` | Create a tenant |
| `PUT` | [`/api/v1/tenants/{id}`](#put-tenants-id) | `TENANT:UPDATE` | Update a tenant |
| `PATCH` | [`/api/v1/tenants/{id}/status`](#patch-tenants-id-status) | `TENANT:UPDATE` | Change a tenant's status |
| `DELETE` | [`/api/v1/tenants/{id}`](#delete-tenants-id) | `TENANT:DELETE` | Delete a tenant |
| `GET` | [`/api/v1/tenants/{id}/config`](#get-tenants-id-config) | `CONFIG:READ` | Tenant configuration |
| `PUT` | [`/api/v1/tenants/{id}/config/{key}`](#put-tenants-id-config-key) | `CONFIG:UPDATE` | Set a tenant configuration value |

## Details

<a id="get-tenants"></a>
### List tenants

`GET /api/v1/tenants`

| | |
|---|---|
| Permission | `TENANT:READ` |
| Success | `200 OK` — plain [TenantListItem](#tenantlistitem)[] **or** paged [TenantListItem](#tenantlistitem) (see notes) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Code or name contains |
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` |  |
| `type` | string: `HOSPITAL`, `NETWORK`, `CLINIC`, `LAB`, `PHARMACY` |  |
| `sort` | string | tenantCode, tenantName, tenantNameAr, status, createdAt, updatedAt, maxUsers, organizationType, licenseNumber. Default createdAt:desc |

- **Two shapes.** With any of `page`, `size`, `sort`, `search`, `status`, `type`: the paged object. With none of them: a plain array of every tenant (for dropdowns).

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-tenants-id"></a>
### Get a tenant

`GET /api/v1/tenants/{id}`

| | |
|---|---|
| Permission | `TENANT:READ` |
| Success | `200 OK` — [TenantListItem](#tenantlistitem) |
| Path | `id` |

Response example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantCode": "AR-MED-001",
  "tenantName": "Al Rajhi Medical",
  "tenantNameAr": "الراجحي الطبية",
  "organizationType": "HOSPITAL",
  "licenseNumber": "LIC-2026-001",
  "status": "ACTIVE",
  "maxUsers": 50,
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Tenant not found: <id> |


<a id="post-tenants"></a>
### Create a tenant

`POST /api/v1/tenants`

| | |
|---|---|
| Permission | `TENANT:CREATE` |
| Success | `201 Created` — [TenantListItem](#tenantlistitem) |
| Request body | [CreateTenantRequest](#createtenantrequest) |

- `tenantId` and `status` in the body are ignored. New tenants start ACTIVE.
- `maxUsers` defaults to 50.

Request example:

```json
{
  "tenantCode": "AR-MED-001",
  "tenantName": "Al Rajhi Medical",
  "tenantNameAr": "الراجحي الطبية",
  "organizationType": "HOSPITAL",
  "licenseNumber": "LIC-2026-001",
  "maxUsers": 50
}
```

Response example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantCode": "AR-MED-001",
  "tenantName": "Al Rajhi Medical",
  "tenantNameAr": "الراجحي الطبية",
  "organizationType": "HOSPITAL",
  "licenseNumber": "LIC-2026-001",
  "status": "ACTIVE",
  "maxUsers": 50,
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 409 | Tenant code already exists |


<a id="put-tenants-id"></a>
### Update a tenant

`PUT /api/v1/tenants/{id}`

| | |
|---|---|
| Permission | `TENANT:UPDATE` |
| Success | `200 OK` — [TenantListItem](#tenantlistitem) |
| Request body | [CreateTenantRequest](#createtenantrequest) |
| Path | `id` |

- Same body as create.

Request example:

```json
{
  "tenantCode": "AR-MED-001",
  "tenantName": "Al Rajhi Medical",
  "tenantNameAr": "الراجحي الطبية",
  "organizationType": "HOSPITAL",
  "licenseNumber": "LIC-2026-001",
  "maxUsers": 50
}
```

Response example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantCode": "AR-MED-001",
  "tenantName": "Al Rajhi Medical",
  "tenantNameAr": "الراجحي الطبية",
  "organizationType": "HOSPITAL",
  "licenseNumber": "LIC-2026-001",
  "status": "ACTIVE",
  "maxUsers": 50,
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Not found |
| 409 | Tenant code already exists |


<a id="patch-tenants-id-status"></a>
### Change a tenant's status

`PATCH /api/v1/tenants/{id}/status`

| | |
|---|---|
| Permission | `TENANT:UPDATE` |
| Success | `200 OK` — [TenantListItem](#tenantlistitem) |
| Request body | [UpdateTenantStatusRequest](#updatetenantstatusrequest) |
| Path | `id` |

- `PENDING` is not a valid status.

Request example:

```json
{
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantCode": "AR-MED-001",
  "tenantName": "Al Rajhi Medical",
  "tenantNameAr": "الراجحي الطبية",
  "organizationType": "HOSPITAL",
  "licenseNumber": "LIC-2026-001",
  "status": "ACTIVE",
  "maxUsers": 50,
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Tenant not found: <id> |


<a id="delete-tenants-id"></a>
### Delete a tenant

`DELETE /api/v1/tenants/{id}`

| | |
|---|---|
| Permission | `TENANT:DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Not found |


<a id="get-tenants-id-config"></a>
### Tenant configuration

`GET /api/v1/tenants/{id}/config`

| | |
|---|---|
| Permission | `CONFIG:READ` |
| Success | `200 OK` — [TenantConfigItem](#tenantconfigitem)[] |
| Path | `id` |

- Plain array of key/value settings. `configValue` is any JSON value.

Response example:

```json
[
  {
    "configKey": "ui.theme",
    "configValue": {},
    "isEncrypted": false,
    "updatedAt": "2026-10-26T09:30:00.000Z",
    "updatedBy": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42"
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Tenant not found: <id> |


<a id="put-tenants-id-config-key"></a>
### Set a tenant configuration value

`PUT /api/v1/tenants/{id}/config/{key}`

| | |
|---|---|
| Permission | `CONFIG:UPDATE` |
| Success | `200 OK` — [TenantConfigItem](#tenantconfigitem) |
| Request body | [TenantConfigRequest](#tenantconfigrequest) |
| Path | `id`, `key` |

- Creates the key if it does not exist. `configValue` can be any JSON value except null.

Request example:

```json
{
  "configValue": {}
}
```

Response example:

```json
{
  "configKey": "ui.theme",
  "configValue": {},
  "isEncrypted": false,
  "updatedAt": "2026-10-26T09:30:00.000Z",
  "updatedBy": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Tenant not found: <id> |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### TenantListItem

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `tenantId` | string (uuid) | omitted when not set |  |
| `tenantCode` | string | no |  |
| `tenantName` | string | omitted when not set |  |
| `tenantNameAr` | string | yes |  |
| `organizationType` | string: `HOSPITAL`, `NETWORK`, `CLINIC`, `LAB`, `PHARMACY` | yes |  |
| `licenseNumber` | string | yes |  |
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` | no |  |
| `maxUsers` | integer | yes | Prefer a number (default 50) |
| `createdAt` | string (date-time) | yes |  |
| `updatedAt` | string (date-time) | yes |  |

### CreateTenantRequest

Extra keys the frontend sends (tenantId, status) are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `tenantCode` | string | **yes** | length ≤ 50 |
| `tenantName` | string | **yes** | length ≤ 255 |
| `tenantNameAr` | string | no | length ≤ 255 |
| `organizationType` | string: `HOSPITAL`, `NETWORK`, `CLINIC`, `LAB`, `PHARMACY` | no | organizationType must be one of the following values: HOSPITAL, NETWORK, CLINIC, LAB, PHARMACY |
| `licenseNumber` | string | no | length ≤ 100 |
| `maxUsers` | integer | no | ≥ 1; ≤ 1000; default 50 |

### UpdateTenantStatusRequest

PENDING is not accepted.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` | **yes** | status must be one of the following values: ACTIVE, SUSPENDED, INACTIVE |

### TenantConfigItem

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `configKey` | string | no |  |
| `configValue` | object | no |  |
| `isEncrypted` | boolean | no |  |
| `updatedAt` | string (date-time) | yes |  |
| `updatedBy` | string (uuid) | yes |  |

### TenantConfigRequest

configValue may be any JSON value (object, array, string, number, boolean); absent or JSON null is a 400.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `configValue` | any JSON | **yes** |  |
