# PMR — UI preferences

> API **v1.5** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

Save the user's PMR screen preferences (last tab, density, grouping, sort, panel layout). `/pmr/context` returns them.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `PUT` | [`/api/v1/pmr/me/preferences`](#put-pmr-me-preferences) | signed in | Save UI preferences (last tab, density, group, sort, panel layout) |

## Details

<a id="put-pmr-me-preferences"></a>
### Save UI preferences (last tab, density, group, sort, panel layout)

`PUT /api/v1/pmr/me/preferences`

Any signed-in user, for their own preferences (no permission code). Fields left out keep their saved value. Send the version from /pmr/context (or the last save); leave it out on the first save. A stale or missing version (saved from another tab or device), or a version on a first save, is 409 VERSION_CONFLICT: reload /pmr/context and retry. A value outside the allowed list is 422. Returns the saved preferences with the new version.

| | |
|---|---|
| Permission | Any signed-in user |
| Success | `200 OK` — envelope → `data`: [UiPreferences](#uipreferences) |
| Request body | [UiPreferencesRequest](#uipreferencesrequest) |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Request example:

```json
{
  "density": "table",
  "groupBy": "ward",
  "version": 3
}
```

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "lastTab": "results",
    "density": "table",
    "groupBy": "ward",
    "sort": "location",
    "version": 4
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
| 409 | `VERSION_CONFLICT` | reload the record, re-apply the edit, resubmit with the new version |
| 422 | `VALIDATION_FAILED` | show errors[].message under errors[].field |


## Types

Field names are exactly as in the JSON. Optional values that were never recorded are `null`.

### UiPreferences

Saved PMR UI preferences; fields never saved are left out.

| Field | Type |
|---|---|
| `lastTab` | string |
| `density` | string |
| `groupBy` | string |
| `sort` | string |
| `panelLayout` | string |
| `version` | integer |

### UiPreferencesRequest

Fields left out keep their saved value; version is the one from /pmr/context, absent on the first save.

| Field | Type | Required | Rules / notes |
|---|---|---|---|
| `lastTab` | string | no |  |
| `density` | string | no |  |
| `groupBy` | string | no |  |
| `sort` | string | no |  |
| `panelLayout` | string | no |  |
| `version` | integer | no |  |
