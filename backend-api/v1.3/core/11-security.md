# Security

> API **v1.3** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Failed sign-in summary.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/security/failed-login-summary`](#get-security-failed-login-summary) | `AUDIT:READ` | Failed sign-in summary |

## Details

<a id="get-security-failed-login-summary"></a>
### Failed sign-in summary

`GET /api/v1/security/failed-login-summary`

| | |
|---|---|
| Permission | `AUDIT:READ` |
| Success | `200 OK` — [FailedLoginSummary](#failedloginsummary) |

**Query parameters** (all optional)

| Name | Type | Meaning |
|---|---|---|
| `from` | date-time | From this time |
| `to` | date-time | Up to this time |

Response example:

```json
{
  "totalFailed": 0,
  "uniqueIps": 0,
  "lockedAccounts": 0,
  "flaggedIps": [
    "string"
  ]
}
```

**Errors** (`message` field of the error body)

| HTTP | Message |
|---|---|
| 400 | Invalid id or query value |
| 401 | Not signed in or session expired (refresh once, then retry) |
| 403 | Insufficient permissions |


## Types

Field names are exactly as in the JSON. "Nullable" says whether the value can be `null`.

### FailedLoginSummary

flaggedIps is never null.

| Field | Type | Nullable | Notes |
|---|---|---|---|
| `totalFailed` | integer | no |  |
| `uniqueIps` | integer | no |  |
| `lockedAccounts` | integer | no |  |
| `flaggedIps` | string[] | no | Never null |
