# EMR — Dashboard

> API **v1.3** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Today's KPIs for the tenant and branch.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/emr/dashboard/summary`](#get-emr-dashboard-summary) | `EMR_DASHBOARD_READ` | Today's KPI summary |
| `POST` | [`/api/v1/emr/dashboard/refresh`](#post-emr-dashboard-refresh) | `EMR_DASHBOARD_REFRESH` | Recompute today's KPI summary |

## Details

<a id="get-emr-dashboard-summary"></a>
### Today's KPI summary

`GET /api/v1/emr/dashboard/summary`

Today (UTC) for the caller's tenant. Branch: X-Branch-Id header, else branchId, else the tenant's headquarters. Computed on first read of the day; POST /refresh recomputes it.

| | |
|---|---|
| Permission | `EMR_DASHBOARD_READ` |
| Success | `200 OK` — envelope → `data`: [DashboardSummaryResponse](#dashboardsummaryresponse) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `branchId` | string (uuid) | no | Branch when X-Branch-Id is not sent |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "summaryDate": "2026-01-15",
    "tenantId": "a0abd516-c1d0-492b-8bfd-30e60166e749",
    "branchId": "5f1c2b3a-7d4e-4a8b-9c6d-1e2f3a4b5c6d",
    "totalPatients": 11,
    "newMrnsToday": 1,
    "activeEncounters": 4,
    "opdVisitsToday": 3,
    "inpatientAdmissions": 1,
    "pendingDischarges": 1,
    "appointmentsToday": 0,
    "appointmentsCancelled": 0,
    "appointmentsNoshow": 0,
    "pendingOrders": 0,
    "completedResults": 0,
    "criticalResults": 0,
    "msgReceivedToday": 0,
    "msgProcessedToday": 0,
    "msgFailedToday": 0,
    "manualEntriesToday": 5,
    "lastRefreshed": "2026-01-15T10:00:00Z"
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


<a id="post-emr-dashboard-refresh"></a>
### Recompute today's KPI summary

`POST /api/v1/emr/dashboard/refresh`

Calls emr.sp_emr_refresh_dashboard and returns the fresh summary. Body is optional.

| | |
|---|---|
| Permission | `EMR_DASHBOARD_REFRESH` |
| Success | `200 OK` — envelope → `data`: [DashboardSummaryResponse](#dashboardsummaryresponse) |
| Request body | [DashboardRefreshRequest](#dashboardrefreshrequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "branchId": "5f1c2b3a-7d4e-4a8b-9c6d-1e2f3a4b5c6d"
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "Dashboard refreshed",
  "data": {
    "summaryDate": "2026-01-15",
    "tenantId": "a0abd516-c1d0-492b-8bfd-30e60166e749",
    "branchId": "5f1c2b3a-7d4e-4a8b-9c6d-1e2f3a4b5c6d",
    "totalPatients": 11,
    "newMrnsToday": 1,
    "activeEncounters": 4,
    "opdVisitsToday": 3,
    "inpatientAdmissions": 1,
    "pendingDischarges": 1,
    "appointmentsToday": 0,
    "appointmentsCancelled": 0,
    "appointmentsNoshow": 0,
    "pendingOrders": 0,
    "completedResults": 0,
    "criticalResults": 0,
    "msgReceivedToday": 0,
    "msgProcessedToday": 0,
    "msgFailedToday": 0,
    "manualEntriesToday": 5,
    "lastRefreshed": "2026-01-15T10:00:00Z"
  },
  "timestamp": "2026-01-15T09:32:00Z",
  "traceId": "0b5e6f2a-3c1d-4e8f-9a7b-2d4c6e8f0a1b"
}
```

**Errors** (`errorCode`)

| HTTP | errorCode | UI action |
|---|---|---|
| 400 | `BAD_REQUEST` | client bug: fix the request |
| 401 | `UNAUTHORIZED` | call POST /auth/refresh once, retry; if it fails go to login |
| 403 | `FORBIDDEN` | hide or disable the action; show 'no permission' |
| 403 | `NOT_IN_BRANCH` | ask the user to pick one of their branches |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### DashboardSummaryResponse

Daily KPI summary (API document section 10), for one tenant and branch.

| Field | Type |
|---|---|
| `summaryDate` | string (date, yyyy-MM-dd) |
| `tenantId` | string (uuid) |
| `branchId` | string (uuid) |
| `totalPatients` | integer |
| `newMrnsToday` | integer |
| `activeEncounters` | integer |
| `opdVisitsToday` | integer |
| `inpatientAdmissions` | integer |
| `pendingDischarges` | integer |
| `appointmentsToday` | integer |
| `appointmentsCancelled` | integer |
| `appointmentsNoshow` | integer |
| `pendingOrders` | integer |
| `completedResults` | integer |
| `criticalResults` | integer |
| `msgReceivedToday` | integer |
| `msgProcessedToday` | integer |
| `msgFailedToday` | integer |
| `manualEntriesToday` | integer |
| `lastRefreshed` | string (date-time, UTC) |

### DashboardRefreshRequest

Optional body of POST /api/v1/emr/dashboard/refresh. branchId is used when X-Branch-Id is not sent. tenantRid / branchRid from the API document are ignored (the tenant comes from the cookie).

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `branchId` | string (uuid) | no |  |
