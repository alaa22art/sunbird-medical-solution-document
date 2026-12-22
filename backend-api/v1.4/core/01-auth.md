# Authentication

> API **v1.4** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Sign in, session check, refresh, password change and sign out. Tokens are only in HttpOnly cookies; the JSON never contains a token.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `POST` | [`/api/v1/auth/register`](#post-auth-register) | public | Register (self sign-up) |
| `POST` | [`/api/v1/auth/login`](#post-auth-login) | public | Sign in |
| `POST` | [`/api/v1/auth/refresh`](#post-auth-refresh) | public | Refresh the session |
| `POST` | [`/api/v1/auth/logout`](#post-auth-logout) | public | Sign out |
| `GET` | [`/api/v1/auth/session`](#get-auth-session) | signed in | Current session profile |
| `PUT` | [`/api/v1/auth/change-password`](#put-auth-change-password) | signed in | Change own password |

## Details

<a id="post-auth-register"></a>
### Register (self sign-up)

`POST /api/v1/auth/register`

| | |
|---|---|
| Permission | Public (no sign-in) |
| Success | `201 Created` — [LoginResponse](#loginresponse) |
| Request body | [RegisterUserRequest](#registeruserrequest) |

- Creates the user and signs them in (sets both cookies), like login.
- `tenantCode` links the user to an existing tenant; empty means no tenant.
- `firstName`/`lastName`/`firstNameAr`/`lastNameAr` are also accepted instead of `fullName`/`fullNameAr`.

Request example:

```json
{
  "username": "sara.ali",
  "email": "user@example.com",
  "password": "Str0ng!Pass",
  "fullName": "Sara Ali",
  "fullNameAr": "سارة علي",
  "firstName": "Sara",
  "lastName": "Ali",
  "firstNameAr": "سارة",
  "lastNameAr": "علي",
  "tenantCode": "AR-MED-001"
}
```

Response example:

```json
{
  "accessTokenExpiresIn": 900000,
  "refreshTokenExpiresIn": 604800000,
  "username": "sara.ali",
  "email": "user@example.com",
  "role": "DOCTOR",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "requirePasswordChange": false,
  "mfaEnabled": false,
  "permissions": [
    "USER_MGMT_READ"
  ]
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 404 | Tenant not found: <tenantCode> |
| 409 | Username already taken: <username> |
| 409 | Email already registered: <email> |


<a id="post-auth-login"></a>
### Sign in

`POST /api/v1/auth/login`

| | |
|---|---|
| Permission | Public (no sign-in) |
| Success | `200 OK` — [LoginResponse](#loginresponse) |
| Request body | [LoginUserRequest](#loginuserrequest) |

- Sets the `access_token` (path `/`, 15 min) and `refresh_token` (path `/api/v1/auth`, 7 days) HttpOnly cookies.
- The body is the session profile. `accessTokenExpiresIn` / `refreshTokenExpiresIn` are milliseconds.
- `rememberMe: true` keeps the refresh cookie for 30 days instead of 7.
- `role` is the user's role codes joined with commas (for example `DOCTOR` or `SUPER_ADMIN,TENANT_ADMIN`), or null. `permissions` is the list of permission codes; use it to show or hide actions.

Request example:

```json
{
  "username": "sara.ali",
  "password": "Str0ng!Pass",
  "rememberMe": false
}
```

Response example:

```json
{
  "accessTokenExpiresIn": 900000,
  "refreshTokenExpiresIn": 604800000,
  "username": "sara.ali",
  "email": "user@example.com",
  "role": "DOCTOR",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "requirePasswordChange": false,
  "mfaEnabled": false,
  "permissions": [
    "USER_MGMT_READ"
  ]
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 401 | Invalid username or password |
| 423 | Account is locked until <ISO time>. The body also has `lockedUntil`. |


<a id="post-auth-refresh"></a>
### Refresh the session

`POST /api/v1/auth/refresh`

| | |
|---|---|
| Permission | Public (no sign-in) |
| Success | `200 OK` — [LoginResponse](#loginresponse) |

- No body: the `refresh_token` cookie is sent automatically (its path is `/api/v1/auth`).
- Rotates **both** cookies. Call it once on a 401, then retry the original request once.
- Returns the same body as login.

Response example:

```json
{
  "accessTokenExpiresIn": 900000,
  "refreshTokenExpiresIn": 604800000,
  "username": "sara.ali",
  "email": "user@example.com",
  "role": "DOCTOR",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "requirePasswordChange": false,
  "mfaEnabled": false,
  "permissions": [
    "USER_MGMT_READ"
  ]
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 401 | Refresh token is required / Invalid or expired refresh token → go to the login page |


<a id="post-auth-logout"></a>
### Sign out

`POST /api/v1/auth/logout`

| | |
|---|---|
| Permission | Public (no sign-in) |
| Success | `204 No Content` — no body |

- Revokes the refresh session and clears both cookies. Always 204.


<a id="get-auth-session"></a>
### Current session profile

`GET /api/v1/auth/session`

| | |
|---|---|
| Permission | Any signed-in user |
| Success | `200 OK` — [SessionProfile](#sessionprofile) |

- Use it on app start to know whether the user is signed in.
- 401 just means "not signed in": do not show an error toast for it.
- Same fields as login, without the two `*ExpiresIn` fields.

Response example:

```json
{
  "username": "sara.ali",
  "email": "user@example.com",
  "role": "DOCTOR",
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "requirePasswordChange": false,
  "mfaEnabled": false,
  "permissions": [
    "USER_MGMT_READ"
  ]
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 401 | Not signed in or session expired (refresh once, then retry) |


<a id="put-auth-change-password"></a>
### Change own password

`PUT /api/v1/auth/change-password`

| | |
|---|---|
| Permission | Any signed-in user |
| Success | `200 OK` — [ChangePasswordResponse](#changepasswordresponse) |
| Request body | [ChangePasswordRequest](#changepasswordrequest) |

- Clears both cookies on success: send the user to the login page.
- Do not send `confirmPassword`; check it in the form.

Request example:

```json
{
  "currentPassword": "Str0ng!Pass",
  "newPassword": "Str0ng!Pass"
}
```

Response example:

```json
{
  "message": "Password changed successfully",
  "requirePasswordChange": false
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Validation Failed — `errors: { field: message }` |
| 400 | Current password is incorrect |
| 400 | New password must be different from the current password |
| 400 | Password must contain at least 8 characters, an uppercase letter, a lowercase letter, a digit, a special character (lists only the missing parts) |
| 401 | Not signed in or session expired (refresh once, then retry) |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### LoginResponse

Tokens travel only as HttpOnly cookies. role and tenantId are serialized even when null; permissions is never null.

| Field | Type |
|---|---|
| `accessTokenExpiresIn` | integer |
| `refreshTokenExpiresIn` | integer |
| `username` | string |
| `email` | string |
| `role` | string |
| `tenantId` | string (uuid) |
| `requirePasswordChange` | boolean |
| `mfaEnabled` | boolean |
| `permissions` | string[] |

### RegisterUserRequest

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `username` | string | **yes** | length 3–100 |
| `email` | string | **yes** | email address |
| `password` | string | **yes** | at least 8 |
| `fullName` | string | no |  |
| `fullNameAr` | string | no |  |
| `firstName` | string | no |  |
| `lastName` | string | no |  |
| `firstNameAr` | string | no |  |
| `lastNameAr` | string | no |  |
| `tenantCode` | string | no |  |

### LoginUserRequest

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `username` | string | **yes** |  |
| `password` | string | **yes** |  |
| `rememberMe` | boolean | no |  |

### SessionProfile

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `username` | string | no |  |
| `email` | string | no |  |
| `role` | string | yes |  |
| `tenantId` | string (uuid) | yes | UUID or null |
| `requirePasswordChange` | boolean | no |  |
| `mfaEnabled` | boolean | no |  |
| `permissions` | string[] | no | Permission codes e.g. USER:READ. Never null — use [] |

### ChangePasswordResponse

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `message` | string | no |  |
| `requirePasswordChange` | boolean | no |  |

### ChangePasswordRequest

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `currentPassword` | string | **yes** | at least 8 |
| `newPassword` | string | **yes** | at least 8 |
