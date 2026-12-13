# Roles

> API **v1.0** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Roles and the permissions they grant.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/roles`](#get-roles) | `ROLE:READ` | List roles |
| `GET` | [`/api/v1/roles/{id}/permissions`](#get-roles-id-permissions) | `ROLE:READ` | A role's permissions |
| `POST` | [`/api/v1/roles/{id}/permissions/batch`](#post-roles-id-permissions-batch) | `GRANT_PERMISSION`, or `REVOKE_PERMISSION` when `revoke: true` | Grant or revoke many permissions |
| `POST` | [`/api/v1/roles/{id}/permissions/{permId}`](#post-roles-id-permissions-permid) | `GRANT_PERMISSION` | Grant one permission |
| `DELETE` | [`/api/v1/roles/{id}/permissions/{permId}`](#delete-roles-id-permissions-permid) | `REVOKE_PERMISSION` | Revoke one permission |
| `GET` | [`/api/v1/roles/{id}`](#get-roles-id) | `ROLE:READ` | Get a role |
| `POST` | [`/api/v1/roles`](#post-roles) | `ROLE:CREATE` | Create a role |
| `PUT` | [`/api/v1/roles/{id}`](#put-roles-id) | `ROLE:UPDATE` | Update a role |
| `DELETE` | [`/api/v1/roles/{id}`](#delete-roles-id) | `ROLE:DELETE` | Delete a role |

## Details

<a id="get-roles"></a>
### List roles

`GET /api/v1/roles`

| | |
|---|---|
| Permission | `ROLE:READ` |
| Success | `200 OK` — plain [RoleOption](#roleoption)[] **or** paged [RoleListItem](#rolelistitem) (see notes) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Code or name contains |
| `status` | string | ACTIVE, INACTIVE |
| `isSystem` | boolean | Only system roles (true) or only tenant roles (false) |
| `tenantId` | uuid | Roles usable in this tenant (global + tenant roles) |
| `sort` | string | roleCode, roleName, status, createdAt, tenantName, isSystemRole. Default roleCode:asc |

- **Two shapes.** With any of `page`, `size`, `sort`, `search`, `status`, `isSystem`: paged `RoleListItem`. Otherwise a plain `RoleOption[]` for pickers.
- `tenantId` alone still returns the plain `RoleOption[]` (used by the group and user role pickers).

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-roles-id-permissions"></a>
### A role's permissions

`GET /api/v1/roles/{id}/permissions`

| | |
|---|---|
| Permission | `ROLE:READ` |
| Success | `200 OK` — [RolePermissionItem](#rolepermissionitem)[] |
| Path | `id` |

Response example:

```json
[
  {
    "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "permissionCode": "USER_MGMT_READ",
    "permissionName": "Read users",
    "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "moduleCode": "USER_MGMT",
    "operation": "CREATE",
    "grantedAt": "2026-10-26T09:30:00.000Z"
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Role not found |


<a id="post-roles-id-permissions-batch"></a>
### Grant or revoke many permissions

`POST /api/v1/roles/{id}/permissions/batch`

| | |
|---|---|
| Permission | `GRANT_PERMISSION`, or `REVOKE_PERMISSION` when `revoke: true` |
| Success | `200 OK` — [RolePermissionItem](#rolepermissionitem)[] |
| Request body | [BatchRolePermissionsRequest](#batchrolepermissionsrequest) |
| Path | `id` |

- `revoke: false` (default) grants the listed permissions; `revoke: true` removes them.
- Returns the role's permissions after the change.

Request example:

```json
{
  "permissionIds": [
    "string"
  ],
  "revoke": false
}
```

Response example:

```json
[
  {
    "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "permissionCode": "USER_MGMT_READ",
    "permissionName": "Read users",
    "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "moduleCode": "USER_MGMT",
    "operation": "CREATE",
    "grantedAt": "2026-10-26T09:30:00.000Z"
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Role not found / Permission not found |


<a id="post-roles-id-permissions-permid"></a>
### Grant one permission

`POST /api/v1/roles/{id}/permissions/{permId}`

| | |
|---|---|
| Permission | `GRANT_PERMISSION` |
| Success | `201 Created` — [RolePermissionItem](#rolepermissionitem) |
| Path | `id`, `permId` |

- No body.

Response example:

```json
{
  "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "permissionCode": "USER_MGMT_READ",
  "permissionName": "Read users",
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "operation": "CREATE",
  "grantedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Role not found / Permission not found |


<a id="delete-roles-id-permissions-permid"></a>
### Revoke one permission

`DELETE /api/v1/roles/{id}/permissions/{permId}`

| | |
|---|---|
| Permission | `REVOKE_PERMISSION` |
| Success | `204 No Content` — no body |
| Path | `id`, `permId` |

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Role permission not found |


<a id="get-roles-id"></a>
### Get a role

`GET /api/v1/roles/{id}`

| | |
|---|---|
| Permission | `ROLE:READ` |
| Success | `200 OK` — [RoleListItem](#rolelistitem) |
| Path | `id` |

Response example:

```json
{
  "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "roleDescription": "Clinical doctor role",
  "isSystemRole": false,
  "status": "ACTIVE",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "permissionCount": 4,
  "userCount": 0,
  "groupCount": 0,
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
| 404 | Role not found |


<a id="post-roles"></a>
### Create a role

`POST /api/v1/roles`

| | |
|---|---|
| Permission | `ROLE:CREATE` |
| Success | `201 Created` — [RoleListItem](#rolelistitem) |
| Request body | [CreateRoleRequest](#createrolerequest) |

- `tenantId` null or missing creates a global role (platform admins only).

Request example:

```json
{
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "roleDescription": "Clinical doctor role",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "roleDescription": "Clinical doctor role",
  "isSystemRole": false,
  "status": "ACTIVE",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "permissionCount": 4,
  "userCount": 0,
  "groupCount": 0,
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
| 403 | Cannot create a role for another tenant |
| 404 | Tenant not found |
| 409 | Role code already exists for this tenant / for a global role |


<a id="put-roles-id"></a>
### Update a role

`PUT /api/v1/roles/{id}`

| | |
|---|---|
| Permission | `ROLE:UPDATE` |
| Success | `200 OK` — [RoleListItem](#rolelistitem) |
| Request body | [CreateRoleRequest](#createrolerequest) |
| Path | `id` |

- Same body as create. `roleId` in the body is ignored.

Request example:

```json
{
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "roleDescription": "Clinical doctor role",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "roleDescription": "Clinical doctor role",
  "isSystemRole": false,
  "status": "ACTIVE",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "permissionCount": 4,
  "userCount": 0,
  "groupCount": 0,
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
| 403 | System role — cannot be modified or deleted. |
| 403 | Cannot modify a global role |
| 404 | Role not found |


<a id="delete-roles-id"></a>
### Delete a role

`DELETE /api/v1/roles/{id}`

| | |
|---|---|
| Permission | `ROLE:DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 403 | System role — cannot be modified or deleted. |
| 404 | Role not found |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### RoleOption

RoleOption (groupsTypes.ts): GET /roles without paging/filter keys.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `roleId` | string (uuid) | no | GET /roles without paging keys |
| `roleCode` | string | no |  |
| `roleName` | string | no |  |
| `roleNameAr` | string | yes |  |
| `isSystemRole` | boolean | no |  |

### RoleListItem

RoleListItem (rolesTypes.ts): GET /roles paged content, GET/POST/PUT /roles/{id}.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `roleId` | string (uuid) | no |  |
| `roleCode` | string | no |  |
| `roleName` | string | no |  |
| `roleNameAr` | string | yes |  |
| `roleDescription` | string | yes |  |
| `isSystemRole` | boolean | no |  |
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` | yes |  |
| `tenantId` | string (uuid) | yes |  |
| `tenantName` | string | yes |  |
| `permissionCount` | integer | no |  |
| `userCount` | integer | no |  |
| `groupCount` | integer | no |  |
| `createdAt` | string (date-time) | yes |  |
| `updatedAt` | string (date-time) | yes |  |

### RolePermissionItem

RolePermissionItem (rolesTypes.ts).

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `permissionId` | string (uuid) | no |  |
| `permissionCode` | string | no |  |
| `permissionName` | string | no |  |
| `moduleId` | string (uuid) | no |  |
| `moduleCode` | string | no |  |
| `operation` | string: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `APPROVE`, `PRINT` | no |  |
| `grantedAt` | string (date-time) | yes |  |

### BatchRolePermissionsRequest

{ permissionIds: uuid[] (unique), revoke?: boolean }.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `permissionIds` | string[] | **yes** |  |
| `revoke` | boolean | no |  |

### CreateRoleRequest

tenantId omitted, null or "" = global role. status accepts SUSPENDED as well (contract: safe on write). Extra keys (roleId, ...) are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `roleCode` | string | **yes** | length ≤ 50; Role code must contain uppercase letters and numbers only |
| `roleName` | string | **yes** | length ≤ 255 |
| `roleNameAr` | string | no | length ≤ 255 |
| `roleDescription` | string | no |  |
| `tenantId` | string | no | tenantId must be a UUID |
| `status` | string | no | status must be one of the following values: ACTIVE, SUSPENDED, INACTIVE |
