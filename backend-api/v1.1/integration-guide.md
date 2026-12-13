# Integration guide — API v1.1

> [back to the v1.1 index](README.md)

How the screens (web and mobile) talk to the Sunbird backend. This covers the rules shared by
every endpoint. Each endpoint's own details (permission, request, response, errors, examples)
are in the module files listed in [README.md](README.md). If something you need is missing,
that is a backend bug: tell the backend team.

## 1. Environments

| | Base URL | Swagger |
|---|---|---|
| Local | `http://localhost:8080/api/v1` | `http://localhost:8080/swagger-ui.html` |
| Render (shared test) | `https://sunbird-core-backend.onrender.com/api/v1` | `https://sunbird-core-backend.onrender.com/swagger-ui.html` |

- Render runs on the free plan. It sleeps after 15 minutes without traffic, and **the first
  request after that takes about a minute**. Show a loading state; do not treat that delay as an
  error. Use a request timeout of at least 90 s for the first call.
- Every merge to `main` deploys to Render. New database migrations run on startup.
- Use `localhost`, not `127.0.0.1`. The cookies are set for the host you call.
- Test logins for each role are shared privately and are not in this repo.

## 2. Authentication: cookies only

- `POST /auth/login` with `{ "username", "password" }` sets two HttpOnly cookies:
  `access_token` (path `/`, 15 min) and `refresh_token` (path `/api/v1/auth`, 7 days). The
  JSON body holds the profile (`username`, `role`, `tenantId`, `permissions`, ...) and **no tokens**.
- Send every request with credentials (`fetch(..., { credentials: 'include' })`,
  axios `withCredentials: true`). Never set an `Authorization` header. There is no Bearer
  auth for any module, the EMR and the mobile app included.
- **On 401:** call `POST /auth/refresh` once (no body; the cookie is sent automatically). It
  rotates both cookies. Then retry the original request once. If refresh fails, go to login.
  Queue parallel requests behind a single refresh.
- `POST /auth/logout` clears the cookies (204).
- **Permissions are inside the access token.** After an admin changes a role, or after a
  release that adds permission codes (EMR sprint 1 did), the user must sign in again or wait
  for the next refresh to see them.

## 3. Response formats: Core vs EMR

Core (admin) endpoints and EMR endpoints use **different formats**. The path tells you which
one you get.

| Paths | Success body | Error body |
|---|---|---|
| `/api/v1/...` (Core: auth, users, tenants, roles, ...) | the object or array itself | `{ timestamp, status, error, message }`; validation 400: `error: "Validation Failed"`, `errors: { field: message }` |
| `/api/v1/emr/...` | `{ success: true, code, message, data, timestamp, traceId }` | `{ success: false, code, message, errorCode, errors: [{ field, message }], traceId }` |
| `/api/v1/fhir/...` (external systems only) | FHIR resource, `application/fhir+json` | FHIR `OperationOutcome` |

Screens never call `/fhir`. That API is for NPHIES, labs and other hospital systems.

One axios interceptor that unwraps EMR responses and normalises errors from both formats:

```ts
api.interceptors.response.use(
  (res) => {
    const body = res.data;
    // EMR envelope -> return only data; Core -> unchanged
    return body && typeof body === 'object' && 'success' in body && 'data' in body
      ? { ...res, data: body.data, envelope: body }
      : res;
  },
  async (error) => {
    const { response, config } = error;
    if (response?.status === 401 && !config._retried && !config.url.includes('/auth/')) {
      config._retried = true;
      await refreshOnce();               // POST /auth/refresh, shared promise
      return api(config);
    }
    const b = response?.data ?? {};
    // Normalised: { status, code, message, fieldErrors: { field: message }, traceId }
    const fieldErrors = Array.isArray(b.errors)
      ? Object.fromEntries(b.errors.map((e) => [e.field, e.message]))  // EMR
      : (b.errors ?? {});                                               // Core
    return Promise.reject({
      status: response?.status,
      code: b.errorCode ?? b.error,      // EMR errorCode, Core error text
      message: b.message,
      fieldErrors,
      traceId: b.traceId ?? response?.headers?.['x-trace-id'],
    });
  },
);
```

**Trace id.** Every EMR and FHIR response has an `X-Trace-Id` header, and EMR bodies also carry
`traceId`. Show it in error toasts ("Reference: ...") so support can find the log line. You
may send your own `X-Trace-Id` (letters, digits, `.`, `_`, `-`, at most 64 characters) to
correlate requests.

## 4. EMR error codes and what the UI should do

| HTTP | `errorCode` | When | UI action |
|---|---|---|---|
| 400 | `BAD_REQUEST` | malformed JSON, wrong type in a path or query parameter, missing parameter | Client bug: fix the request |
| 401 | `UNAUTHORIZED` | no or expired cookie | Refresh once and retry, else go to login |
| 403 | `FORBIDDEN` | missing permission, or a tenant you may not use | Hide or disable the action; show "no permission" |
| 403 | `NOT_IN_BRANCH` | `X-Branch-Id` is not a branch of your tenant | Ask the user to pick one of their branches |
| 404 | `NOT_FOUND` | no such record, **or it belongs to another tenant** | Show "not found" |
| 405 | `METHOD_NOT_ALLOWED` | wrong HTTP method | Client bug |
| 409 | `MRN_EXISTS` | MRN already used in this tenant | Show under the MRN field (`errors[0].field = "mrn"`) |
| 409 | `VISIT_NUMBER_EXISTS` | visit number already used in this tenant | Show under the visit number field |
| 409 | `VERSION_CONFLICT` | someone saved the record after you loaded it | Reload, re-apply the edit, resubmit with the new `version` |
| 409 | `INVALID_STATUS_TRANSITION` | for example FINISHED → ARRIVED | Reload; offer only the allowed next statuses |
| 409 | `CONFLICT` | other database uniqueness conflict | Show a generic conflict message |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | body is not JSON | Client bug: send `Content-Type: application/json` |
| 422 | `VALIDATION_FAILED` | field validation | Show each `errors[].message` under `errors[].field` (nested fields look like `contact.email`, `identifiers[0].idType`) |
| 500 | `INTERNAL_ERROR` | server bug | Generic error with the trace id |

Each endpoint's module file (and Swagger) lists the exact codes it can return.

**Unknown fields are ignored** (Core and EMR). Sending extra keys (for example `tenantId` or `userId`) is never
an error.

## 5. Tenant and branch

- **Tenant** comes from the signed-in user's cookie. Never send it in a body; it is ignored.
  Every EMR read and write is limited to that tenant, and another tenant's record answers 404.
- A **platform admin** (SUPER_ADMIN, ADMIN) has no tenant. They must send
  `X-Tenant-Id: <tenant uuid>` on EMR calls, or the call answers 403 `FORBIDDEN`. A tenant user
  may send it only for a tenant they have been given access to.
- **Branch:** send `X-Branch-Id: <branch uuid>` with the branch the user picked. It must be a
  branch of the tenant, or the call answers 403 `NOT_IN_BRANCH`.
  - Creating an encounter needs a branch: the header, or `branchId` in the body (the header wins).
  - The dashboard uses the header, then `branchId`, then the tenant's headquarters branch.

## 6. Paging and search

EMR lists use the same paged shape as Core:

```json
{ "content": [ ... ], "page": 0, "size": 20, "totalElements": 57, "totalPages": 3, "last": false }
```

- `page` is 0-based. `size` defaults to 20 and must be 1–100 (otherwise 422).
- In EMR responses this object sits inside `data`.
- `GET /emr/patients/search?q=` matches MRN, national id and names (English or Arabic), and
  returns the newest first. Encounters of a patient also come newest first.

### Core lists

- Core lists accept `page` (0-based), `size` (default 20), and on most lists `search` and
  `sort=field:asc|desc`. Send the direction: a known field without `:asc` sorts descending.
  Each list's allowed sort fields are in its module file.
- **Two shapes:** `GET /tenants`, `/branches`, `/roles` and `/modules` return a plain array when
  you send none of their paging/filter parameters, and the paged object otherwise. Each module
  file lists the exact keys. The other Core lists are always paged.
- Core `DELETE` answers `204` with no body (except `DELETE /users/{id}/sessions/all`: `200`
  `{ "terminated": n }`). Deletes are soft: the record disappears from lists.

## 7. Dates and times

- Times are ISO-8601 in UTC with `Z`, for example `2026-01-15T09:32:00Z`. Core times carry
  milliseconds (`2026-10-21T07:15:30.123Z`); parse both with a standard ISO parser. Send them the same way;
  an offset such as `+03:00` is accepted and converted to UTC.
- Dates without a time (`dateOfBirth`, `summaryDate`, `expiryDate`) are `yyyy-MM-dd`.
- Convert to the user's time zone only for display. The dashboard's "today" is the UTC day.

## 8. Bilingual fields `{ en, ar }`

Records with names in two languages have the separate fields plus a ready-made `name`
object:

```json
"firstName": "Ahmed", "lastName": "Al-Rashidi",
"firstNameAr": "أحمد", "lastNameAr": "الرشيدي",
"fullName": "Ahmed Al-Rashidi",
"name": { "en": "Ahmed Al-Rashidi", "ar": "أحمد الرشيدي" }
```

Show `name[locale]`, falling back to `name.en` when the Arabic one is `null`. Send the separate
fields when you create or update a record.

## 9. Optimistic locking (`version`)

Every EMR record has a `version`. To change it:

1. Keep the `version` you got when you loaded the record.
2. Send it back in the body:
   - `PUT /emr/patients/{rid}`: **required** (422 without it).
   - `PATCH /emr/encounters/{rid}/status`: optional, because the API document's body has none.
     **Always send it from the screens**: without it, the change is not checked against a
     concurrent edit (only the transition rules apply).
3. The response has the new `version`. Use it for the next edit.
4. **409 `VERSION_CONFLICT`** means someone else saved first. Reload, show the user the
   current data, and let them re-apply their change.

`If-Match`/ETag headers and `Idempotency-Key` are **not used yet**. The version in the body is the
only concurrency control for now. This guide will say so when that changes.

## 10. Permissions

- Each endpoint needs one permission code; its module file shows it. Use the `permissions` array from login to show or hide actions.
  `availableActions` per record does not exist yet.
- SUPER_ADMIN and ADMIN pass every check. TENANT_ADMIN does not; it has the codes it was given.
- EMR sprint 1 codes (system roles):

| Code | NURSE | DOCTOR | RECEPTIONIST | TENANT_ADMIN |
|---|---|---|---|---|
| `PATIENT_MGMT_READ` | ✓ (new) | ✓ | ✓ | ✓ |
| `PATIENT_MGMT_CREATE` / `_UPDATE` | | ✓ | ✓ | ✓ |
| `ENCOUNTER_MGMT_READ` | ✓ | ✓ | ✓ | ✓ |
| `ENCOUNTER_MGMT_CREATE` | ✓ | ✓ | ✓ | ✓ |
| `ENCOUNTER_MGMT_UPDATE` | ✓ | ✓ | | ✓ |
| `EMR_DASHBOARD_READ` | ✓ | ✓ | ✓ | ✓ |
| `EMR_DASHBOARD_REFRESH` | | | | ✓ |

(The PATIENT_MGMT rows for DOCTOR, RECEPTIONIST and TENANT_ADMIN were already in place.)

## 11. Where else to look

- **Module files** in this folder: every endpoint with its permission, request and response
  fields, examples and errors. Start from [README.md](README.md).
- **Swagger UI** on the running server: `/swagger-ui.html`. Pick the group in the top-right
  selector (`core`, `emr`, `fhir`). The raw OpenAPI specs are at `/api-docs/core`,
  `/api-docs/emr` and `/api-docs/fhir`. To try calls there, sign in with `POST /auth/login` in
  the core group first; the browser keeps the cookie.
- **Bruno collection** in [`collection/`](collection/): open the folder in Bruno, pick the
  `local` or `render` environment, set `username`/`password` as secret variables (never commit
  them), run **Auth / Login**, then any request.
- **What changed:** [../CHANGELOG.md](../CHANGELOG.md).
