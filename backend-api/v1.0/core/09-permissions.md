# Permissions

> API **v1.0** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Permission codes. The codes a user holds come back in `permissions` at sign-in.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/permissions`](#get-permissions) | `PERMISSION:READ` | List permissions |
| `GET` | [`/api/v1/permissions/{id}`](#get-permissions-id) | `PERMISSION:READ` | Get a permission |
| `POST` | [`/api/v1/permissions`](#post-permissions) | `PERMISSION:CREATE` | Create a permission |
| `PUT` | [`/api/v1/permissions/{id}`](#put-permissions-id) | `PERMISSION:UPDATE` | Update a permission |
| `DELETE` | [`/api/v1/permissions/{id}`](#delete-permissions-id) | `PERMISSION:DELETE` | Delete a permission |

## Details

<a id="get-permissions"></a>
### List permissions

`GET /api/v1/permissions`

| | |
|---|---|
| Permission | `PERMISSION:READ` |
| Success | `200 OK` — paged [PermissionListItem](#permissionlistitem) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `moduleId` | uuid | Only this module |
| `operation` | string: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `APPROVE`, `PRINT` |  |
| `sort` | string | permissionCode, permissionName, operation, createdAt, moduleName. Default: module display order |

- Always paged. There is no `search` parameter.

Response example:

```json
{
  "content": [
    {
      "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "permissionCode": "USER_MGMT_READ",
      "permissionName": "Read users",
      "permissionNameAr": "قراءة المستخدمين",
      "operation": "CREATE",
      "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "moduleCode": "USER_MGMT",
      "moduleName": "User Management",
      "moduleNameAr": "إدارة المستخدمين",
      "roleCount": 2,
      "createdAt": "2026-10-26T09:30:00.000Z",
      "updatedAt": "2026-10-26T09:30:00.000Z"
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


<a id="get-permissions-id"></a>
### Get a permission

`GET /api/v1/permissions/{id}`

| | |
|---|---|
| Permission | `PERMISSION:READ` |
| Success | `200 OK` — [PermissionListItem](#permissionlistitem) |
| Path | `id` |

Response example:

```json
{
  "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "permissionCode": "USER_MGMT_READ",
  "permissionName": "Read users",
  "permissionNameAr": "قراءة المستخدمين",
  "operation": "CREATE",
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "roleCount": 2,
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
| 404 | Permission not found |


<a id="post-permissions"></a>
### Create a permission

`POST /api/v1/permissions`

| | |
|---|---|
| Permission | `PERMISSION:CREATE` |
| Success | `201 Created` — [PermissionListItem](#permissionlistitem) |
| Request body | [CreatePermissionRequest](#createpermissionrequest) |

Request example:

```json
{
  "permissionCode": "USER_MGMT_READ",
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "operation": "CREATE",
  "permissionName": "Read users",
  "permissionNameAr": "قراءة المستخدمين"
}
```

Response example:

```json
{
  "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "permissionCode": "USER_MGMT_READ",
  "permissionName": "Read users",
  "permissionNameAr": "قراءة المستخدمين",
  "operation": "CREATE",
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "roleCount": 2,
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
| 404 | Module not found |
| 409 | Permission code already exists |
| 409 | A permission for this module and operation already exists |


<a id="put-permissions-id"></a>
### Update a permission

`PUT /api/v1/permissions/{id}`

| | |
|---|---|
| Permission | `PERMISSION:UPDATE` |
| Success | `200 OK` — [PermissionListItem](#permissionlistitem) |
| Request body | [CreatePermissionRequest](#createpermissionrequest) |
| Path | `id` |

- Same body as create. `permissionId` in the body is ignored.

Request example:

```json
{
  "permissionCode": "USER_MGMT_READ",
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "operation": "CREATE",
  "permissionName": "Read users",
  "permissionNameAr": "قراءة المستخدمين"
}
```

Response example:

```json
{
  "permissionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "permissionCode": "USER_MGMT_READ",
  "permissionName": "Read users",
  "permissionNameAr": "قراءة المستخدمين",
  "operation": "CREATE",
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "roleCount": 2,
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
| 404 | Permission not found |
| 409 | Permission code already exists |
| 409 | A permission for this module and operation already exists |


<a id="delete-permissions-id"></a>
### Delete a permission

`DELETE /api/v1/permissions/{id}`

| | |
|---|---|
| Permission | `PERMISSION:DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Permission not found |
| 409 | Permission is assigned to one or more roles and cannot be deleted |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### PermissionListItem

(paged) and GET/POST/PUT /permissions/{id}.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `permissionId` | string (uuid) | no |  |
| `permissionCode` | string | no |  |
| `permissionName` | string | no |  |
| `permissionNameAr` | string | yes |  |
| `operation` | string: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `APPROVE`, `PRINT` | no |  |
| `moduleId` | string (uuid) | no |  |
| `moduleCode` | string | no |  |
| `moduleName` | string | no |  |
| `moduleNameAr` | string | yes |  |
| `roleCount` | integer | no |  |
| `createdAt` | string (date-time) | yes |  |
| `updatedAt` | string (date-time) | yes |  |

### CreatePermissionRequest

Extra keys (permissionId, ...) are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `permissionCode` | string | **yes** | length ≤ 50; Permission code must contain uppercase letters, numbers, colons, dots, hyphens, or underscores |
| `moduleId` | string | **yes** | moduleId must be a UUID |
| `operation` | string: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `APPROVE`, `PRINT` | **yes** | Operation must be CREATE, READ, UPDATE, DELETE, EXPORT, APPROVE, or PRINT |
| `permissionName` | string | **yes** | length ≤ 255 |
| `permissionNameAr` | string | no | length ≤ 255 |
