# Admin dashboard

> API **v1.2** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Counters for the admin home page.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/dashboard/stats`](#get-dashboard-stats) | signed in | Admin dashboard counters |

## Details

<a id="get-dashboard-stats"></a>
### Admin dashboard counters

`GET /api/v1/dashboard/stats`

| | |
|---|---|
| Permission | Any signed-in user |
| Success | `200 OK` — [DashboardStats](#dashboardstats) |

- Counts for the caller's tenant (everything for platform admins).
- `activityByDay[].date` is `yyyy-MM-dd`.

Response example:

```json
{
  "tenantCount": 0,
  "userCount": 0,
  "activeSessionCount": 0,
  "auditCount24h": 0,
  "activityByDay": [
    {
      "date": "string",
      "count": 0
    }
  ]
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 401 | Not signed in or session expired (refresh once, then retry) |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### DashboardStats

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `tenantCount` | integer | no |  |
| `userCount` | integer | no |  |
| `activeSessionCount` | integer | no |  |
| `auditCount24h` | integer | no |  |
| `activityByDay` | [ActivityByDay](#activitybyday)[] | no | date = YYYY-MM-DD |

### ActivityByDay

One day of dashboard activity; date is "YYYY-MM-DD" (UTC day).

| Field | Type |
|---|---|
| `date` | string |
| `count` | integer |
