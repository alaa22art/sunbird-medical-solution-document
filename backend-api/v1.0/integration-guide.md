# Integration guide — API v1.0 (Core admin)

> [back to the v1.0 index](README.md) · v1.0 is superseded by [v1.1](../v1.1/README.md), which keeps
> every v1.0 endpoint unchanged and adds the EMR module.

How the admin screens talk to the Sunbird backend. Each endpoint's own details are in the
module files listed in [README.md](README.md).

## 1. Environments

| | Base URL | Swagger |
|---|---|---|
| Local | `http://localhost:8080/api/v1` | `http://localhost:8080/swagger-ui.html` |
| Render (shared test) | `https://sunbird-core-backend.onrender.com/api/v1` | `https://sunbird-core-backend.onrender.com/swagger-ui.html` |

- Render runs on the free plan. It sleeps after 15 minutes without traffic, and **the first
  request after that takes about a minute**. Show a loading state and use a timeout of at least
  90 s for the first call.
- Use `localhost`, not `127.0.0.1`. The cookies are set for the host you call.
- Test logins are shared privately and are not in this repo.

## 2. Authentication: cookies only

- `POST /auth/login` with `{ "username", "password" }` sets two HttpOnly cookies:
  `access_token` (path `/`, 15 min) and `refresh_token` (path `/api/v1/auth`, 7 days, 30 days
  with `rememberMe: true`). The JSON body holds the profile and **no tokens**.
- Send every request with credentials (`fetch(..., { credentials: 'include' })`, axios
  `withCredentials: true`). Never set an `Authorization` header.
- **On 401:** call `POST /auth/refresh` once (no body). It rotates both cookies. Retry the
  original request once. If refresh fails, go to login. Queue parallel requests behind one refresh.
- `GET /auth/session` on app start tells you whether the user is signed in (401 = not signed in).
- `POST /auth/logout` clears the cookies (204).
- Permissions are inside the access token: after a role change the user must sign in again or
  wait for the next refresh.

## 3. Response and error format

- Success: the object or array itself (no envelope).
- Error: `{ "timestamp", "status", "error", "message" }`. Show `message` in the toast.
- Validation error: `400`, `error: "Validation Failed"`, `errors: { field: message }` (an object,
  not an array).
- `423` on login when the account is locked; the body also has `lockedUntil`.
- **Unknown fields are ignored.** Extra keys such as `userId` or `tenantId` in a body are never
  an error.

| HTTP | Meaning | UI action |
|---|---|---|
| 400 | Validation or bad value | Show `errors` under the fields, `message` otherwise |
| 401 | Not signed in / expired | Refresh once and retry, else go to login |
| 403 | Missing permission, or another tenant's data | Hide or disable the action |
| 404 | Not found | Show "not found" |
| 409 | Duplicate code, limit reached, or still in use | Show `message` |
| 423 | Account locked | Show `message` |

## 4. Lists, paging and sorting

```json
{ "content": [ ... ], "page": 0, "size": 20, "totalElements": 57, "totalPages": 3, "last": false }
```

- `page` is 0-based; `size` defaults to 20.
- Most lists accept `search` and `sort=field:asc|desc`. Send the direction: a known field
  without `:asc` sorts descending. Allowed sort fields are in each module file.
- **Two shapes:** `GET /tenants`, `/branches`, `/roles` and `/modules` return a plain array when
  you send none of their paging/filter parameters, and the paged object otherwise.
- `DELETE` answers `204` with no body, except `DELETE /users/{id}/sessions/all` (`200`,
  `{ "terminated": n }`). Deletes are soft.

## 5. Field conventions

- JSON is camelCase. Boolean flags keep their `is` prefix: `isHeadquarters`, `isSystemRole`,
  `isSystemModule`, `isActive`, `isRevoked`, `isEncrypted`.
- Times are ISO-8601 UTC strings with milliseconds, for example `2026-10-21T07:15:30.123Z`.
  Dates without a time are `yyyy-MM-dd`.
- Arabic text is in separate `...Ar` fields (`tenantNameAr`, `roleNameAr`, ...).

## 6. Permissions

- Each endpoint needs the permission code shown in its module file. Use the `permissions` array
  from login to show or hide actions.
- SUPER_ADMIN and ADMIN pass every check. TENANT_ADMIN does not; it has the codes it was given.
- Tenant users only see their own tenant's data; platform admins see every tenant.

## 7. Where else to look

- Module files: start from [README.md](README.md).
- Swagger UI on the running server: `/swagger-ui.html`.
- What changed since: [../CHANGELOG.md](../CHANGELOG.md).
