# Sessions

> API **v1.0** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Active sign-in sessions across users.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/sessions/active`](#get-sessions-active) | `SESSION:READ` | List active sessions |
| `DELETE` | [`/api/v1/sessions/{sessionId}`](#delete-sessions-sessionid) | `SESSION:DELETE` | End a session |

## Details

<a id="get-sessions-active"></a>
### List active sessions

`GET /api/v1/sessions/active`

| | |
|---|---|
| Permission | `SESSION:READ` |
| Success | `200 OK` — paged [ActiveSessionItem](#activesessionitem) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Username or name contains |

Response example:

```json
{
  "content": [
    {
      "sessionId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "loginAt": "2026-10-26T09:30:00.000Z",
      "lastActivityAt": "2026-10-26T09:30:00.000Z",
      "ipAddress": "10.0.0.15",
      "userAgent": "Mozilla/5.0",
      "expiresAt": "2026-10-26T09:30:00.000Z",
      "isActive": false,
      "isRevoked": false,
      "userId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "username": "sara.ali",
      "fullName": "Sara Ali",
      "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
      "tenantName": "Al Rajhi Medical"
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


<a id="delete-sessions-sessionid"></a>
### End a session

`DELETE /api/v1/sessions/{sessionId}`

| | |
|---|---|
| Permission | `SESSION:DELETE` |
| Success | `204 No Content` — no body |
| Path | `sessionId` |

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 403 | Cannot terminate session for another tenant |
| 404 | Session not found |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### ActiveSessionItem

Frontend ActiveSessionItem: UserSessionItem fields plus the session's user and tenant.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `sessionId` | string (uuid) |  |  |
| `loginAt` | string (date-time) |  |  |
| `lastActivityAt` | string (date-time) |  |  |
| `ipAddress` | string |  |  |
| `userAgent` | string |  |  |
| `expiresAt` | string (date-time) |  |  |
| `isActive` | boolean |  |  |
| `isRevoked` | boolean |  |  |
| `userId` | string (uuid) | no | extends UserSessionItem |
| `username` | string | no |  |
| `fullName` | string | yes |  |
| `tenantId` | string (uuid) | yes |  |
| `tenantName` | string | yes |  |
