# Groups

> API **v1.1** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

User groups. Roles given to a group apply to every member.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/groups`](#get-groups) | `GROUP:READ` | List groups |
| `GET` | [`/api/v1/groups/{id}/members`](#get-groups-id-members) | `GROUP:READ` | Group members |
| `GET` | [`/api/v1/groups/{id}/roles`](#get-groups-id-roles) | `GROUP:READ` | Group roles |
| `GET` | [`/api/v1/groups/{id}`](#get-groups-id) | `GROUP:READ` | Get a group |
| `POST` | [`/api/v1/groups`](#post-groups) | `GROUP:CREATE` | Create a group |
| `PUT` | [`/api/v1/groups/{id}`](#put-groups-id) | `GROUP:UPDATE` | Update a group |
| `DELETE` | [`/api/v1/groups/{id}`](#delete-groups-id) | `GROUP:DELETE` | Delete a group |
| `POST` | [`/api/v1/groups/{id}/members/{userId}`](#post-groups-id-members-userid) | `GROUP:UPDATE` | Add a user to a group |
| `DELETE` | [`/api/v1/groups/{id}/members/{userId}`](#delete-groups-id-members-userid) | `GROUP:UPDATE` | Remove a user from a group |
| `POST` | [`/api/v1/groups/{id}/roles/{roleId}`](#post-groups-id-roles-roleid) | `ASSIGN_ROLE` | Give a role to a group |
| `DELETE` | [`/api/v1/groups/{id}/roles/{roleId}`](#delete-groups-id-roles-roleid) | `REVOKE_ROLE` | Remove a role from a group |

## Details

<a id="get-groups"></a>
### List groups

`GET /api/v1/groups`

| | |
|---|---|
| Permission | `GROUP:READ` |
| Success | `200 OK` — paged [GroupListItem](#grouplistitem) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Code or name contains |
| `status` | string | ACTIVE, SUSPENDED, INACTIVE |
| `tenantId` | uuid | Only this tenant |
| `sort` | string | groupCode, groupName, status, createdAt, tenantName. Default groupCode:asc |

- Always paged.

Response example:

```json
{
  "content": [
    {
      "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "groupCode": "NIGHT_NURSES",
      "groupName": "Night Shift Nurses",
      "groupNameAr": "ممرضات المناوبة الليلية",
      "groupDescription": "Nurses on the night rota",
      "status": "ACTIVE",
      "memberCount": 12,
      "roleCount": 2,
      "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "tenantName": "Al Rajhi Medical",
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


<a id="get-groups-id-members"></a>
### Group members

`GET /api/v1/groups/{id}/members`

| | |
|---|---|
| Permission | `GROUP:READ` |
| Success | `200 OK` — [GroupMemberItem](#groupmemberitem)[] |
| Path | `id` |

- `fullName` is never null (empty string when unknown).

Response example:

```json
[
  {
    "memberId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "username": "sara.ali",
    "email": "user@example.com",
    "fullName": "Sara Ali",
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
| 404 | Group not found |


<a id="get-groups-id-roles"></a>
### Group roles

`GET /api/v1/groups/{id}/roles`

| | |
|---|---|
| Permission | `GROUP:READ` |
| Success | `200 OK` — [GroupRoleItem](#grouproleitem)[] |
| Path | `id` |

Response example:

```json
[
  {
    "groupRoleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
    "roleCode": "DOCTOR",
    "roleName": "Doctor",
    "roleNameAr": "طبيب",
    "isSystemRole": false,
    "assignedAt": "2026-10-26T09:30:00.000Z",
    "inheritedMemberCount": 12
  }
]
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Group not found |


<a id="get-groups-id"></a>
### Get a group

`GET /api/v1/groups/{id}`

| | |
|---|---|
| Permission | `GROUP:READ` |
| Success | `200 OK` — [GroupListItem](#grouplistitem) |
| Path | `id` |

Response example:

```json
{
  "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "groupCode": "NIGHT_NURSES",
  "groupName": "Night Shift Nurses",
  "groupNameAr": "ممرضات المناوبة الليلية",
  "groupDescription": "Nurses on the night rota",
  "status": "ACTIVE",
  "memberCount": 12,
  "roleCount": 2,
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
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
| 404 | Group not found |


<a id="post-groups"></a>
### Create a group

`POST /api/v1/groups`

| | |
|---|---|
| Permission | `GROUP:CREATE` |
| Success | `201 Created` — [GroupListItem](#grouplistitem) |
| Request body | [CreateGroupRequest](#creategrouprequest) |

Request example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "groupCode": "NIGHT_NURSES",
  "groupName": "Night Shift Nurses",
  "groupNameAr": "ممرضات المناوبة الليلية",
  "groupDescription": "Nurses on the night rota",
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "groupCode": "NIGHT_NURSES",
  "groupName": "Night Shift Nurses",
  "groupNameAr": "ممرضات المناوبة الليلية",
  "groupDescription": "Nurses on the night rota",
  "status": "ACTIVE",
  "memberCount": 12,
  "roleCount": 2,
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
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
| 403 | Cannot create a group for another tenant |
| 404 | Tenant not found |
| 409 | Group code already exists for this tenant |


<a id="put-groups-id"></a>
### Update a group

`PUT /api/v1/groups/{id}`

| | |
|---|---|
| Permission | `GROUP:UPDATE` |
| Success | `200 OK` — [GroupListItem](#grouplistitem) |
| Request body | [CreateGroupRequest](#creategrouprequest) |
| Path | `id` |

- Same body as create. `groupId` in the body is ignored.

Request example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "groupCode": "NIGHT_NURSES",
  "groupName": "Night Shift Nurses",
  "groupNameAr": "ممرضات المناوبة الليلية",
  "groupDescription": "Nurses on the night rota",
  "status": "ACTIVE"
}
```

Response example:

```json
{
  "groupId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "groupCode": "NIGHT_NURSES",
  "groupName": "Night Shift Nurses",
  "groupNameAr": "ممرضات المناوبة الليلية",
  "groupDescription": "Nurses on the night rota",
  "status": "ACTIVE",
  "memberCount": 12,
  "roleCount": 2,
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "tenantName": "Al Rajhi Medical",
  "createdAt": "2026-10-26T09:30:00.000Z",
  "updatedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 400 | A group cannot be moved to another tenant |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Group not found |
| 409 | Group code already exists for this tenant |


<a id="delete-groups-id"></a>
### Delete a group

`DELETE /api/v1/groups/{id}`

| | |
|---|---|
| Permission | `GROUP:DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Group not found |


<a id="post-groups-id-members-userid"></a>
### Add a user to a group

`POST /api/v1/groups/{id}/members/{userId}`

| | |
|---|---|
| Permission | `GROUP:UPDATE` |
| Success | `201 Created` — [GroupMemberItem](#groupmemberitem) |
| Path | `id`, `userId` |

- No body.

Response example:

```json
{
  "memberId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "username": "sara.ali",
  "email": "user@example.com",
  "fullName": "Sara Ali",
  "joinedAt": "2026-10-26T09:30:00.000Z"
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 403 | Cannot add a user from another tenant to this group |
| 404 | User not found |
| 409 | User is already a member of this group |


<a id="delete-groups-id-members-userid"></a>
### Remove a user from a group

`DELETE /api/v1/groups/{id}/members/{userId}`

| | |
|---|---|
| Permission | `GROUP:UPDATE` |
| Success | `204 No Content` — no body |
| Path | `id`, `userId` |

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Group member not found |


<a id="post-groups-id-roles-roleid"></a>
### Give a role to a group

`POST /api/v1/groups/{id}/roles/{roleId}`

| | |
|---|---|
| Permission | `ASSIGN_ROLE` |
| Success | `201 Created` — [GroupRoleItem](#grouproleitem) |
| Path | `id`, `roleId` |

- No body.

Response example:

```json
{
  "groupRoleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "roleCode": "DOCTOR",
  "roleName": "Doctor",
  "roleNameAr": "طبيب",
  "isSystemRole": false,
  "assignedAt": "2026-10-26T09:30:00.000Z",
  "inheritedMemberCount": 12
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
| 409 | Role is already assigned to this group |


<a id="delete-groups-id-roles-roleid"></a>
### Remove a role from a group

`DELETE /api/v1/groups/{id}/roles/{roleId}`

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
| 404 | Group role not found |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### GroupListItem

GroupListItem (groupsTypes.ts): GET /groups content, GET/POST/PUT /groups/{id}.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `groupId` | string (uuid) | no |  |
| `groupCode` | string | no |  |
| `groupName` | string | no |  |
| `groupNameAr` | string | yes |  |
| `groupDescription` | string | yes |  |
| `status` | string: `ACTIVE`, `SUSPENDED`, `INACTIVE` | no |  |
| `memberCount` | integer | no |  |
| `roleCount` | integer | no |  |
| `tenantId` | string (uuid) | no |  |
| `tenantName` | string | yes |  |
| `createdAt` | string (date-time) | yes |  |
| `updatedAt` | string (date-time) | yes |  |

### GroupMemberItem

GroupMemberItem (groupsTypes.ts). fullName is never null.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `memberId` | string (uuid) | no |  |
| `userId` | string (uuid) | no |  |
| `username` | string | no |  |
| `email` | string | no |  |
| `fullName` | string | no |  |
| `joinedAt` | string (date-time) | yes |  |

### GroupRoleItem

GroupRoleItem (groupsTypes.ts).

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `groupRoleId` | string (uuid) | no |  |
| `roleId` | string (uuid) | no |  |
| `roleCode` | string | no |  |
| `roleName` | string | no |  |
| `roleNameAr` | string | yes |  |
| `isSystemRole` | boolean | no |  |
| `assignedAt` | string (date-time) | yes |  |
| `inheritedMemberCount` | integer | no |  |

### CreateGroupRequest

Extra keys (groupId, ...) are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `tenantId` | string | **yes** | tenantId must be a UUID |
| `groupCode` | string | **yes** | length ≤ 50; Group code must contain uppercase letters and numbers only |
| `groupName` | string | **yes** | length ≤ 255 |
| `groupNameAr` | string | no | length ≤ 255 |
| `groupDescription` | string | no |  |
| `status` | string | no | status must be one of the following values: ACTIVE, SUSPENDED, INACTIVE |
