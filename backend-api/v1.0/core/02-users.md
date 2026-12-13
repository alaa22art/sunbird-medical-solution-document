# Users

> API **v1.0** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

User accounts, their status, sessions, roles, groups and effective permissions.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/users`](#get-users) | `USER_MGMT_READ` | List users |
| `PATCH` | [`/api/v1/users/bulk-status`](#patch-users-bulk-status) | `USER_MGMT_UPDATE` | Change the status of several users |
| `GET` | [`/api/v1/users/{id}`](#get-users-id) | `USER_MGMT_READ` | Get a user |
| `POST` | [`/api/v1/users`](#post-users) | `USER_MGMT_CREATE` | Create a user |
| `PUT` | [`/api/v1/users/{id}`](#put-users-id) | `USER_MGMT_UPDATE` | Update a user |
| `PATCH` | [`/api/v1/users/{id}/status`](#patch-users-id-status) | `USER_MGMT_UPDATE` | Change a user's status |
| `POST` | [`/api/v1/users/{id}/reset-password`](#post-users-id-reset-password) | `USER_MGMT_UPDATE` | Reset a user's password |
| `DELETE` | [`/api/v1/users/{id}`](#delete-users-id) | `USER_MGMT_DELETE` | Delete a user |
| `GET` | [`/api/v1/users/{id}/sessions`](#get-users-id-sessions) | `USER_MGMT_READ` | A user's sessions |
| `DELETE` | [`/api/v1/users/{id}/sessions/all`](#delete-users-id-sessions-all) | `USER_MGMT_UPDATE` | Sign a user out everywhere |
| `GET` | [`/api/v1/users/{id}/roles`](#get-users-id-roles) | `USER_MGMT_READ` | A user's roles |
| `POST` | [`/api/v1/users/{id}/roles/{roleId}`](#post-users-id-roles-roleid) | `ASSIGN_ROLE` | Assign a role to a user |
| `DELETE` | [`/api/v1/users/{id}/roles/{roleId}`](#delete-users-id-roles-roleid) | `REVOKE_ROLE` | Remove a role from a user |
| `GET` | [`/api/v1/users/{id}/groups`](#get-users-id-groups) | `USER_MGMT_READ` | A user's groups |
| `GET` | [`/api/v1/users/{id}/effective-permissions`](#get-users-id-effective-permissions) | `USER_MGMT_READ` | A user's effective permissions |

## Details

<a id="get-users"></a>
### List users

`GET /api/v1/users`

| | |
|---|---|
| Permission | `USER_MGMT_READ` |
| Success | `200 OK` — paged [UserListItem](#userlistitem) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Contains, case-insensitive: username, email, names |
| `status` | string: `ACTIVE`, `SUSPENDED`, `LOCKED`, `INACTIVE` | ACTIVE, SUSPENDED, LOCKED, INACTIVE |
| `tenantId` | uuid | Only this tenant (platform admins) |
| `sort` | string | username, email, firstName, lastName, status, lastLoginAt, createdAt, tenantName. Default username:asc |

- Always paged.
- Tenant users only see users of their own tenant.

Response example:

```json
{
  "content": [
    {
      "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "username": "sara.ali",
      "email": "user@example.com",
      "firstName": "Sara",
      "lastName": "Ali",
      "firstNameAr": "سارة",
      "lastNameAr": "علي",
      "fullName": "Sara Ali",
      "fullNameAr": "سارة علي",
      "role": "ADMIN",
      "status": "ACTIVE",
      "mfaEnabled": false,
      "requirePasswordChange": false,
      "lastLoginAt": "2026-10-26T09:30:00.000Z",
      "lastLoginIp": "10.0.0.15",
      "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "tenantName": "Al Rajhi Medical",
      "createdAt": "2026-10-26T09:30:00.000Z",
      "updatedAt": "2026-10-26T09:30:00.000Z",
      "temporaryPassword": "Tmp!x7Qp2LmN"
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


<a id="patch-users-bulk-status"></a>
### Change the status of several users

`PATCH /api/v1/users/bulk-status`

| | |
|---|---|
| Permission | `USER_MGMT_UPDATE` |
| Success | `200 OK` — [UpdatedCount](#updatedcount) |
| Request body | [BulkUpdateUserStatusRequest](#bulkupdateuserstatusrequest) |

- Returns how many users were updated.

Request example:

```json
{
  "userIds": [
    "string"
  ],
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "updated": 0
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-users-id"></a>
### Get a user

`GET /api/v1/users/{id}`

| | |
|---|---|
| Permission | `USER_MGMT_READ` |
| Success | `200 OK` — [UserListItem](#userlistitem) |
| Path | `id` |

Response example:

```json
{
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "fullName": "Sara Ali",
  "fullNameAr": "سارة علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false,
  "requirePasswordChange": false,
  "lastLoginAt": "2026-10-26T09:30:00.000Z",
  "lastLoginIp": "10.0.0.15",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z",
  "temporaryPassword": "Tmp!x7Qp2LmN"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | User not found: <id> |


<a id="post-users"></a>
### Create a user

`POST /api/v1/users`

| | |
|---|---|
| Permission | `USER_MGMT_CREATE` |
| Success | `201 Created` — [UserListItem](#userlistitem) |
| Request body | [CreateUserRequest](#createuserrequest) |

- The response includes `temporaryPassword` once: show it to the admin. The user must change it at first sign-in (`requirePasswordChange: true`).
- A tenant admin can only create users in their own tenant; `tenantId` is required for platform admins.

Request example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false
}
```

Response example:

```json
{
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "fullName": "Sara Ali",
  "fullNameAr": "سارة علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false,
  "requirePasswordChange": false,
  "lastLoginAt": "2026-10-26T09:30:00.000Z",
  "lastLoginIp": "10.0.0.15",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z",
  "temporaryPassword": "Tmp!x7Qp2LmN"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 400 | Tenant is required |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 403 | Cannot create a user for another tenant |
| 404 | Tenant not found |
| 409 | Username already taken: <username> |
| 409 | Email already registered: <email> |
| 409 | Tenant has reached the maximum of <n> users |


<a id="put-users-id"></a>
### Update a user

`PUT /api/v1/users/{id}`

| | |
|---|---|
| Permission | `USER_MGMT_UPDATE` |
| Success | `200 OK` — [UserListItem](#userlistitem) |
| Request body | [CreateUserRequest](#createuserrequest) |
| Path | `id` |

- Same body as create. `userId` in the body is ignored.

Request example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false
}
```

Response example:

```json
{
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "fullName": "Sara Ali",
  "fullNameAr": "سارة علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false,
  "requirePasswordChange": false,
  "lastLoginAt": "2026-10-26T09:30:00.000Z",
  "lastLoginIp": "10.0.0.15",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z",
  "temporaryPassword": "Tmp!x7Qp2LmN"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | User not found: <id> |
| 409 | Email already registered: <email> |


<a id="patch-users-id-status"></a>
### Change a user's status

`PATCH /api/v1/users/{id}/status`

| | |
|---|---|
| Permission | `USER_MGMT_UPDATE` |
| Success | `200 OK` — [UserListItem](#userlistitem) |
| Request body | [UpdateUserStatusRequest](#updateuserstatusrequest) |
| Path | `id` |

Request example:

```json
{
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "fullName": "Sara Ali",
  "fullNameAr": "سارة علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false,
  "requirePasswordChange": false,
  "lastLoginAt": "2026-10-26T09:30:00.000Z",
  "lastLoginIp": "10.0.0.15",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z",
  "temporaryPassword": "Tmp!x7Qp2LmN"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | User not found: <id> |


<a id="post-users-id-reset-password"></a>
### Reset a user's password

`POST /api/v1/users/{id}/reset-password`

| | |
|---|---|
| Permission | `USER_MGMT_UPDATE` |
| Success | `200 OK` — [UserListItem](#userlistitem) |
| Path | `id` |

- No body. The response has the new `temporaryPassword`.

Response example:

```json
{
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "fullName": "Sara Ali",
  "fullNameAr": "سارة علي",
  "role": "ADMIN",
  "status": "ACTIVE",
  "mfaEnabled": false,
  "requirePasswordChange": false,
  "lastLoginAt": "2026-10-26T09:30:00.000Z",
  "lastLoginIp": "10.0.0.15",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z",
  "temporaryPassword": "Tmp!x7Qp2LmN"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | User not found: <id> |


<a id="delete-users-id"></a>
### Delete a user

`DELETE /api/v1/users/{id}`

| | |
|---|---|
| Permission | `USER_MGMT_DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 400 | Cannot delete your own account |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | User not found: <id> |


<a id="get-users-id-sessions"></a>
### A user's sessions

`GET /api/v1/users/{id}/sessions`

| | |
|---|---|
| Permission | `USER_MGMT_READ` |
| Success | `200 OK` — [UserSessionItem](#usersessionitem)[] |
| Path | `id` |

- Plain array, not paged.

Response example:

```json
[
  {
    "sessionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "loginAt": "2026-10-26T09:30:00.000Z",
    "lastActivityAt": "2026-10-26T09:30:00.000Z",
    "ipAddress": "10.0.0.15",
    "userAgent": "Mozilla/5.0",
    "expiresAt": "2026-10-26T09:30:00.000Z",
    "isActive": false,
    "isRevoked": false
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="delete-users-id-sessions-all"></a>
### Sign a user out everywhere

`DELETE /api/v1/users/{id}/sessions/all`

| | |
|---|---|
| Permission | `USER_MGMT_UPDATE` |
| Success | `200 OK` — [TerminatedCount](#terminatedcount) |
| Path | `id` |

- **200 with a body**, not 204: `{ "terminated": <count> }`.

Response example:

```json
{
  "terminated": 0
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-users-id-roles"></a>
### A user's roles

`GET /api/v1/users/{id}/roles`

| | |
|---|---|
| Permission | `USER_MGMT_READ` |
| Success | `200 OK` — [UserRoleItem](#userroleitem)[] |
| Path | `id` |

- Includes roles inherited from groups: `source: "GROUP"`, with `groupId`/`groupName` set and `userRoleId: null`.

Response example:

```json
[
  {
    "userRoleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "roleCode": "DOCTOR",
    "roleName": "Doctor",
    "roleNameAr": "طبيب",
    "isSystemRole": false,
    "assignedAt": "2026-10-26T09:30:00.000Z",
    "source": "string",
    "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "groupName": "Night Shift Nurses"
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="post-users-id-roles-roleid"></a>
### Assign a role to a user

`POST /api/v1/users/{id}/roles/{roleId}`

| | |
|---|---|
| Permission | `ASSIGN_ROLE` |
| Success | `201 Created` — [UserRoleItem](#userroleitem) |
| Path | `id`, `roleId` |

- No body.

Response example:

```json
{
  "userRoleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "isSystemRole": false,
  "assignedAt": "2026-10-26T09:30:00.000Z",
  "source": "string",
  "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "groupName": "Night Shift Nurses"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 403 | Cannot assign a role from another tenant |
| 404 | Role not found |
| 409 | Role is already assigned to this user |


<a id="delete-users-id-roles-roleid"></a>
### Remove a role from a user

`DELETE /api/v1/users/{id}/roles/{roleId}`

| | |
|---|---|
| Permission | `REVOKE_ROLE` |
| Success | `204 No Content` — no body |
| Path | `id`, `roleId` |

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | User role not found |


<a id="get-users-id-groups"></a>
### A user's groups

`GET /api/v1/users/{id}/groups`

| | |
|---|---|
| Permission | `USER_MGMT_READ` |
| Success | `200 OK` — [UserGroupItem](#usergroupitem)[] |
| Path | `id` |

Response example:

```json
[
  {
    "memberId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "groupCode": "NIGHT_NURSES",
    "groupName": "Night Shift Nurses",
    "groupNameAr": "ممرضات المناوبة الليلية",
    "status": "ACTIVE",
    "joinedAt": "2026-10-26T09:30:00.000Z"
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-users-id-effective-permissions"></a>
### A user's effective permissions

`GET /api/v1/users/{id}/effective-permissions`

| | |
|---|---|
| Permission | `USER_MGMT_READ` |
| Success | `200 OK` — [EffectivePermissionItem](#effectivepermissionitem)[] |
| Path | `id` |

- Every permission the user gets, directly or through groups. `sources` says how (`DIRECT`, `GROUP`); never null.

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
    "sources": [
      "string"
    ]
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### UserListItem

role is the API role (ADMIN|USER|MANAGER), never a raw role code. temporaryPassword is only present on create and reset-password.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `userId` | string (uuid) | no |  |
| `username` | string | no |  |
| `email` | string | no |  |
| `firstName` | string | yes |  |
| `lastName` | string | yes |  |
| `firstNameAr` | string | yes |  |
| `lastNameAr` | string | yes |  |
| `fullName` | string | yes |  |
| `fullNameAr` | string | yes |  |
| `role` | string: `ADMIN`, `USER`, `MANAGER` | no | API mapped role, not SUPER_ADMIN |
| `status` | string: `ACTIVE`, `SUSPENDED`, `LOCKED`, `INACTIVE` | no |  |
| `mfaEnabled` | boolean | no |  |
| `requirePasswordChange` | boolean | no |  |
| `lastLoginAt` | string (date-time) | yes | ISO |
| `lastLoginIp` | string | yes |  |
| `tenantId` | string (uuid) | yes |  |
| `tenantName` | string | yes |  |
| `createdAt` | string (date-time) | yes | ISO |
| `updatedAt` | string (date-time) | yes | ISO |
| `temporaryPassword` | string | omitted when not set | Only create/reset-password |

### UpdatedCount

{ "updated": n }.

| Field | Type |
|---|---|
| `updated` | integer |

### BulkUpdateUserStatusRequest

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `userIds` | string[] | **yes** | not empty |
| `status` | string: `ACTIVE`, `SUSPENDED`, `LOCKED`, `INACTIVE` | **yes** | status must be one of the following values: ACTIVE, SUSPENDED, LOCKED, INACTIVE |

### CreateUserRequest

The frontend also sends userId on PUT; unknown keys are ignored. Enum fields are validated as strings so a bad value is a field-level 400.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `tenantId` | string | no | tenantId must be a UUID |
| `username` | string | **yes** | length 3–100; Username must be lowercase alphanumeric with underscores or dots |
| `email` | string | **yes** | email address; length ≤ 255 |
| `firstName` | string | **yes** | length ≤ 100 |
| `lastName` | string | **yes** | length ≤ 100 |
| `firstNameAr` | string | no | length ≤ 100 |
| `lastNameAr` | string | no | length ≤ 100 |
| `role` | string: `ADMIN`, `USER`, `MANAGER` | no | role must be one of the following values: ADMIN, USER, MANAGER |
| `status` | string: `ACTIVE`, `SUSPENDED`, `LOCKED`, `INACTIVE` | no | status must be one of the following values: ACTIVE, SUSPENDED, LOCKED, INACTIVE |
| `mfaEnabled` | boolean | no |  |

### UpdateUserStatusRequest

The frontend also sends userId.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `status` | string: `ACTIVE`, `SUSPENDED`, `LOCKED`, `INACTIVE` | **yes** | status must be one of the following values: ACTIVE, SUSPENDED, LOCKED, INACTIVE |

### UserSessionItem

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `sessionId` | string (uuid) | no |  |
| `loginAt` | string (date-time) | yes |  |
| `lastActivityAt` | string (date-time) | yes |  |
| `ipAddress` | string | yes |  |
| `userAgent` | string | yes |  |
| `expiresAt` | string (date-time) | yes |  |
| `isActive` | boolean | no |  |
| `isRevoked` | boolean | no |  |

### TerminatedCount

200 { "terminated": n }.

| Field | Type |
|---|---|
| `terminated` | integer |

### UserRoleItem

Frontend UserRoleItem. source is DIRECT (core.user_roles, userRoleId set) or GROUP (inherited through an active group; userRoleId null, groupId/groupName set).

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `userRoleId` | string (uuid) | yes | null for inherited GROUP rows |
| `roleId` | string (uuid) | no |  |
| `roleCode` | string | no |  |
| `roleName` | string | no |  |
| `roleNameAr` | string | yes |  |
| `isSystemRole` | boolean | no |  |
| `assignedAt` | string (date-time) | yes |  |
| `source` | string | no |  |
| `groupId` | string (uuid) | yes |  |
| `groupName` | string | yes |  |

### UserGroupItem

Frontend UserGroupItem: one active group membership of a user.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `memberId` | string (uuid) | no |  |
| `groupId` | string (uuid) | no |  |
| `groupCode` | string | no |  |
| `groupName` | string | no |  |
| `groupNameAr` | string | yes |  |
| `status` | string: `ACTIVE`, `SUSPENDED`, `LOCKED`, `INACTIVE` | no |  |
| `joinedAt` | string (date-time) | yes |  |

### EffectivePermissionItem

Frontend EffectivePermissionItem. sources is DIRECT and/or GROUP, never null.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `permissionId` | string (uuid) | no |  |
| `permissionCode` | string | no |  |
| `permissionName` | string | no |  |
| `moduleId` | string (uuid) | no |  |
| `moduleCode` | string | no |  |
| `operation` | string: `CREATE`, `READ`, `UPDATE`, `DELETE`, `EXPORT`, `APPROVE`, `PRINT` | no |  |
| `sources` | string[] | no | Never null |
