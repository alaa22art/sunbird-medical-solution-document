# Branches

> API **v1.4** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Branches of a tenant. One branch per tenant is the headquarters.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/branches`](#get-branches) | `BRANCH:READ` | List branches |
| `GET` | [`/api/v1/branches/{id}`](#get-branches-id) | `BRANCH:READ` | Get a branch |
| `POST` | [`/api/v1/branches`](#post-branches) | `BRANCH:CREATE` | Create a branch |
| `PUT` | [`/api/v1/branches/{id}`](#put-branches-id) | `BRANCH:UPDATE` | Update a branch |
| `PATCH` | [`/api/v1/branches/{id}/status`](#patch-branches-id-status) | `BRANCH:UPDATE` | Change a branch's status |
| `DELETE` | [`/api/v1/branches/{id}`](#delete-branches-id) | `BRANCH:DELETE` | Delete a branch |

## Details

<a id="get-branches"></a>
### List branches

`GET /api/v1/branches`

| | |
|---|---|
| Permission | `BRANCH:READ` |
| Success | `200 OK` — plain [BranchListItem](#branchlistitem)[] **or** paged [BranchListItem](#branchlistitem) (see notes) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `page` | integer | 0-based page |
| `size` | integer | Page size, default 20 |
| `search` | string | Code or name contains |
| `tenantId` | uuid | Only this tenant |
| `status` | string: `ACTIVE`, `INACTIVE` |  |
| `type` | string: `MAIN`, `REGIONAL`, `SATELLITE` |  |
| `hqOnly` | boolean | Only headquarters branches (`hq-only` also accepted) |
| `sort` | string | branchCode, branchName, branchType, tenantName, city, status. Default branchCode:asc |

- **Two shapes.** With any of `page`, `size`, `sort`, `search`, `status`, `tenantId`, `hqOnly`, `type`: the paged object. With none: a plain array.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


<a id="get-branches-id"></a>
### Get a branch

`GET /api/v1/branches/{id}`

| | |
|---|---|
| Permission | `BRANCH:READ` |
| Success | `200 OK` — [BranchListItem](#branchlistitem) |
| Path | `id` |

Response example:

```json
{
  "branchId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "branchCode": "MAIN",
  "plateCode": "RUH",
  "branchName": "Riyadh Main Branch",
  "branchNameAr": "الفرع الرئيسي",
  "branchType": "MAIN",
  "isHeadquarters": false,
  "licenseNumber": "LIC-2026-001",
  "contactEmail": "user@example.com",
  "contactPhone": "+966500000000",
  "address": "King Fahd Rd",
  "city": "Riyadh",
  "region": "Riyadh",
  "status": "ACTIVE",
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
| 404 | Branch not found |


<a id="post-branches"></a>
### Create a branch

`POST /api/v1/branches`

| | |
|---|---|
| Permission | `BRANCH:CREATE` |
| Success | `201 Created` — [BranchListItem](#branchlistitem) |
| Request body | [CreateBranchRequest](#createbranchrequest) |

- `plateCode` (from v1.4) is optional: 3 upper-case letters, unique in the tenant. Left out, it defaults to one derived from `branchCode`. The PMR shows it on plates and banners.

Request example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "branchCode": "MAIN",
  "branchName": "Riyadh Main Branch",
  "branchNameAr": "الفرع الرئيسي",
  "branchType": "MAIN",
  "isHeadquarters": false,
  "city": "Riyadh",
  "status": "ACTIVE",
  "licenseNumber": "LIC-2026-001",
  "contactEmail": "user@example.com",
  "contactPhone": "+966500000000",
  "address": "King Fahd Rd",
  "region": "Riyadh",
  "plateCode": "RUH"
}
```

Response example:

```json
{
  "branchId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "branchCode": "MAIN",
  "plateCode": "RUH",
  "branchName": "Riyadh Main Branch",
  "branchNameAr": "الفرع الرئيسي",
  "branchType": "MAIN",
  "isHeadquarters": false,
  "licenseNumber": "LIC-2026-001",
  "contactEmail": "user@example.com",
  "contactPhone": "+966500000000",
  "address": "King Fahd Rd",
  "city": "Riyadh",
  "region": "Riyadh",
  "status": "ACTIVE",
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
| 403 | Cannot create a branch for another tenant |
| 404 | Tenant not found |
| 409 | Branch code already exists for this tenant |
| 409 | Only one headquarters branch is allowed per tenant |
| 409 | Tenant branch limit of <n> has been reached |
| 409 | Plate code <XYZ> is already used by another branch of this tenant |


<a id="put-branches-id"></a>
### Update a branch

`PUT /api/v1/branches/{id}`

| | |
|---|---|
| Permission | `BRANCH:UPDATE` |
| Success | `200 OK` — [BranchListItem](#branchlistitem) |
| Request body | [CreateBranchRequest](#createbranchrequest) |
| Path | `id` |

- Same body as create. `branchId` in the body is ignored.

Request example:

```json
{
  "tenantId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "branchCode": "MAIN",
  "branchName": "Riyadh Main Branch",
  "branchNameAr": "الفرع الرئيسي",
  "branchType": "MAIN",
  "isHeadquarters": false,
  "city": "Riyadh",
  "status": "ACTIVE",
  "licenseNumber": "LIC-2026-001",
  "contactEmail": "user@example.com",
  "contactPhone": "+966500000000",
  "address": "King Fahd Rd",
  "region": "Riyadh",
  "plateCode": "RUH"
}
```

Response example:

```json
{
  "branchId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "branchCode": "MAIN",
  "plateCode": "RUH",
  "branchName": "Riyadh Main Branch",
  "branchNameAr": "الفرع الرئيسي",
  "branchType": "MAIN",
  "isHeadquarters": false,
  "licenseNumber": "LIC-2026-001",
  "contactEmail": "user@example.com",
  "contactPhone": "+966500000000",
  "address": "King Fahd Rd",
  "city": "Riyadh",
  "region": "Riyadh",
  "status": "ACTIVE",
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
| 400 | A branch cannot be moved to another tenant |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Branch not found |
| 409 | Branch code already exists for this tenant |
| 409 | Only one headquarters branch is allowed per tenant |
| 409 | Plate code <XYZ> is already used by another branch of this tenant |


<a id="patch-branches-id-status"></a>
### Change a branch's status

`PATCH /api/v1/branches/{id}/status`

| | |
|---|---|
| Permission | `BRANCH:UPDATE` |
| Success | `200 OK` — [BranchListItem](#branchlistitem) |
| Request body | [UpdateBranchStatusRequest](#updatebranchstatusrequest) |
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
  "branchId": "3f6c2b1e-8d4a-4c1f-9b2e-5a7d0c9e1f42",
  "branchCode": "MAIN",
  "plateCode": "RUH",
  "branchName": "Riyadh Main Branch",
  "branchNameAr": "الفرع الرئيسي",
  "branchType": "MAIN",
  "isHeadquarters": false,
  "licenseNumber": "LIC-2026-001",
  "contactEmail": "user@example.com",
  "contactPhone": "+966500000000",
  "address": "King Fahd Rd",
  "city": "Riyadh",
  "region": "Riyadh",
  "status": "ACTIVE",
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
| 404 | Branch not found |


<a id="delete-branches-id"></a>
### Delete a branch

`DELETE /api/v1/branches/{id}`

| | |
|---|---|
| Permission | `BRANCH:DELETE` |
| Success | `204 No Content` — no body |
| Path | `id` |

- Soft delete.

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |
| 404 | Branch not found |
| 409 | Cannot delete the headquarters branch while other branches exist |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### BranchListItem

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `branchId` | string (uuid) | omitted when not set |  |
| `branchCode` | string | no |  |
| `plateCode` | string |  |  |
| `branchName` | string | no |  |
| `branchNameAr` | string | yes |  |
| `branchType` | string: `MAIN`, `REGIONAL`, `SATELLITE` | yes |  |
| `isHeadquarters` | boolean | no |  |
| `licenseNumber` | string | yes |  |
| `contactEmail` | string | yes |  |
| `contactPhone` | string | yes |  |
| `address` | string | yes |  |
| `city` | string | yes |  |
| `region` | string | yes |  |
| `status` | string: `ACTIVE`, `INACTIVE` | no |  |
| `tenantId` | string (uuid) | no |  |
| `tenantName` | string | yes |  |
| `createdAt` | string (date-time) | yes |  |
| `updatedAt` | string (date-time) | yes |  |

### CreateBranchRequest

Extra keys such as branchId are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `tenantId` | string | **yes** | tenantId must be a UUID |
| `branchCode` | string | **yes** | length ≤ 50; Branch code must contain uppercase letters and numbers only |
| `branchName` | string | **yes** | length ≤ 255 |
| `branchNameAr` | string | no | length ≤ 255 |
| `branchType` | string: `MAIN`, `REGIONAL`, `SATELLITE` | **yes** | branchType must be one of the following values: MAIN, REGIONAL, SATELLITE |
| `isHeadquarters` | boolean | no |  |
| `city` | string | no | length ≤ 100 |
| `status` | string: `ACTIVE`, `INACTIVE` | no | status must be one of the following values: ACTIVE, INACTIVE |
| `licenseNumber` | string | no | length ≤ 100 |
| `contactEmail` | string | no | email address; length ≤ 255 |
| `contactPhone` | string | no | length ≤ 50 |
| `address` | string | no | length ≤ 500 |
| `region` | string | no | length ≤ 100 |
| `plateCode` | string | no | plateCode must be exactly 3 upper-case letters (A-Z); Optional PMR plate prefix: three upper-case letters, unique in the tenant. Create without it: a default is derived from branchCode. Update without it: unchanged. |

### UpdateBranchStatusRequest

Extra keys such as branchId are ignored.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `status` | string: `ACTIVE`, `INACTIVE` | **yes** | status must be one of the following values: ACTIVE, INACTIVE |
