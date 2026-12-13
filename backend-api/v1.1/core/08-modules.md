# Modules

> API **v1.1** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Modules group permissions (one permission per module and operation).

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/modules`](#get-modules) | `MODULE:READ` | List modules |
| `GET` | [`/api/v1/modules/{id}`](#get-modules-id) | `MODULE:READ` | Get a module |
| `POST` | [`/api/v1/modules`](#post-modules) | `MODULE:CREATE` | Create a module |
| `PUT` | [`/api/v1/modules/{id}`](#put-modules-id) | `MODULE:UPDATE` | Update a module |
| `DELETE` | [`/api/v1/modules/{id}`](#delete-modules-id) | `MODULE:DELETE` | Delete a module |

## Details

<a id="get-modules"></a>
### List modules

`GET /api/v1/modules`

| | |
|---|---|
| Permission | `MODULE:READ` |
| Success | `200 OK` — plain [ModuleCatalogItem](#modulecatalogitem)[] **or** paged [ModuleListItem](#modulelistitem) (see notes) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Code or name contains |
| `status` | string | ACTIVE, INACTIVE |
| `sort` | string | moduleCode, moduleName, status, createdAt, displayOrder. Default moduleCode:asc |

- **Two shapes.** No query: `ModuleCatalogItem[]`, each with its `permissions` (used by the permission matrix). With any of `page`, `size`, `sort`, `search`, `status`: paged `ModuleListItem` with `permissionCount` and no nested permissions.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-modules-id"></a>
### Get a module

`GET /api/v1/modules/{id}`

| | |
|---|---|
| Permission | `MODULE:READ` |
| Success | `200 OK` — [ModuleListItem](#modulelistitem) |
| Path | `id` |

Response example:

```json
{
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "moduleDescription": "Users, roles and groups",
  "isSystemModule": false,
  "displayOrder": 1,
  "status": "ACTIVE",
  "permissionCount": 4,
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
| 404 | Module not found |


<a id="post-modules"></a>
### Create a module

`POST /api/v1/modules`

| | |
|---|---|
| Permission | `MODULE:CREATE` |
| Success | `201 Created` — [ModuleListItem](#modulelistitem) |
| Request body | [CreateModuleRequest](#createmodulerequest) |

Request example:

```json
{
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "moduleDescription": "Users, roles and groups",
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "moduleDescription": "Users, roles and groups",
  "isSystemModule": false,
  "displayOrder": 1,
  "status": "ACTIVE",
  "permissionCount": 4,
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
| 409 | Module code already exists |


<a id="put-modules-id"></a>
### Update a module

`PUT /api/v1/modules/{id}`

| | |
|---|---|
| Permission | `MODULE:UPDATE` |
| Success | `200 OK` — [ModuleListItem](#modulelistitem) |
| Request body | [CreateModuleRequest](#createmodulerequest) |
| Path | `id` |

- Same body as create. `moduleId` in the body is ignored.

Request example:

```json
{
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "moduleDescription": "Users, roles and groups",
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "moduleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "moduleCode": "USER_MGMT",
  "moduleName": "User Management",
  "moduleNameAr": "إدارة المستخدمين",
  "moduleDescription": "Users, roles and groups",
  "isSystemModule": false,
  "displayOrder": 1,
  "status": "ACTIVE",
  "permissionCount": 4,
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
| 403 | System module — cannot be modified or deleted. |
| 404 | Module not found |


<a id="delete-modules-id"></a>
### Delete a module

`DELETE /api/v1/modules/{id}`

| | |
|---|---|
| Permission | `MODULE:DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 403 | System module — cannot be modified or deleted. |
| 404 | Module not found |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### ModuleCatalogItem

Item of GET /modules (catalog shape): a module with its permissions (never omitted, [] when none).

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `moduleId` | string (uuid) | no |  |
| `moduleCode` | string | no |  |
| `moduleName` | string | no |  |
| `moduleNameAr` | string | yes |  |
| `moduleDescription` | string | yes |  |
| `isSystemModule` | boolean | no |  |
| `displayOrder` | integer | yes |  |
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` | no |  |
| `permissions` | [ModulePermissionItem](#modulepermissionitem)[] | no | Never omit — use [] |

### ModuleListItem

(paged) and GET/POST/PUT /modules/{id}.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `moduleId` | string (uuid) | no |  |
| `moduleCode` | string | no |  |
| `moduleName` | string | no |  |
| `moduleNameAr` | string | yes |  |
| `moduleDescription` | string | yes |  |
| `isSystemModule` | boolean | no |  |
| `displayOrder` | integer | yes |  |
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` | no |  |
| `permissionCount` | integer | no |  |
| `createdAt` | string (date-time) | yes |  |
| `updatedAt` | string (date-time) | yes |  |

### CreateModuleRequest

Extra keys (moduleId, ...) are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `moduleCode` | string | **yes** | length ≤ 50; Module code must contain uppercase letters and numbers only |
| `moduleName` | string | **yes** | length ≤ 255 |
| `moduleNameAr` | string | no | length ≤ 255 |
| `moduleDescription` | string | no |  |
| `status` | string | no | status must be one of the following values: ACTIVE, INACTIVE; ACTIVE (default) or INACTIVE. |

### ModulePermissionItem

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `permissionId` | string (uuid) | no |  |
| `permissionCode` | string | no |  |
| `permissionName` | string | no |  |
| `permissionNameAr` | string | yes |  |
| `operation` | string: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `APPROVE`, `PRINT` | no |  |
