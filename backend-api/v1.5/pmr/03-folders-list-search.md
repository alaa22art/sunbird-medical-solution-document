# PMR — Folders, list and quick find

> API **v1.5** · [index](../README.md) · [integration guide](../integration-guide.md) · server: `http://localhost:8080` (local) or `https://sunbird-core-backend.onrender.com` (Render)

The list view: the folder pane with counts, the grouped and sorted list of a folder, and quick find by MRN, name or national id.

**Rules the screens rely on** (ids are EMR `rid`s, allergy status NR vs NKA, nationality only with `PMR_VIEW_NATIONALITY`, alert letters, `availableActions`, board refresh): [integration guide §13](../integration-guide.md#13-pmr-patient-medical-record-rules-the-screens-rely-on). Same envelope, errors, cookies and `X-Tenant-Id` / `X-Branch-Id` headers as EMR.

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | [`/api/v1/pmr/folders`](#get-pmr-folders) | `PMR_READ` | Folder pane with counts: My patients, wards, Pre-admissions, Closed 24h, New results |
| `GET` | [`/api/v1/pmr/list`](#get-pmr-list) | `PMR_READ` | Grouped list rows of a folder |
| `GET` | [`/api/v1/pmr/search`](#get-pmr-search) | `PMR_READ` | Quick find by MRN, name (en or ar) or national id |

## Details

<a id="get-pmr-folders"></a>
### Folder pane with counts: My patients, wards, Pre-admissions, Closed 24h, New results

`GET /api/v1/pmr/folders`

Counts of the board rows (open encounters and those closed in the last 24 hours) of the caller's tenant. MY: encounters whose attending is the caller (attending = their user id). WARD:<code>: one folder per ward (or clinic) with at least one row, sorted by code; the label is the ward code until wards have names. PREADMIT: class PA. CLOSED_24H: closed in the last 24 hours. NEW_RESULTS: patients with results of the types the caller may read that they have not marked seen; highlight = count > 0 (only on this folder). MY, PREADMIT, CLOSED_24H and NEW_RESULTS are always returned, in that order around the wards.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [Folder](#folder)[] |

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
  "data": [
    {
      "key": "MY",
      "label": {
        "en": "My patients",
        "ar": "مرضاي"
      },
      "count": 6
    },
    {
      "key": "WARD:MED",
      "label": {
        "en": "MED",
        "ar": "MED"
      },
      "count": 9
    },
    {
      "key": "WARD:SUR",
      "label": {
        "en": "SUR",
        "ar": "SUR"
      },
      "count": 4
    },
    {
      "key": "PREADMIT",
      "label": {
        "en": "Pre-admissions",
        "ar": "ما قبل الدخول"
      },
      "count": 1
    },
    {
      "key": "CLOSED_24H",
      "label": {
        "en": "Closed in the last 24 h",
        "ar": "أُغلقت خلال 24 ساعة"
      },
      "count": 2
    },
    {
      "key": "NEW_RESULTS",
      "label": {
        "en": "New results",
        "ar": "نتائج جديدة"
      },
      "count": 3,
      "highlight": true
    }
  ],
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


<a id="get-pmr-list"></a>
### Grouped list rows of a folder

`GET /api/v1/pmr/list`

Rows of the folder (see /folders) in groups. groupBy: ward (default; rows without a ward in group NONE, last), class (IP, OP, ED, DC, PA), attending (by name; NONE last), none (one group ALL). sort inside a group: location (default: ward, room, bed, name), name, los (longest stay first), admitTime (newest first). Paging counts rows; a group's count is its size over every page, so the same group can continue on the next page. encounterState: ACTIVE (default: open + closed in the last 24 h), OPEN, CLOSED. q: MRN, visit number, national id or name (en or ar), % and _ are plain characters. tags: SIMILAR_NAME (flag N), DECEASED, CLOSED. unread: results of the types the caller may read newer than they last marked seen.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [ListPage](#listpage) |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `folder` | string | no |  |
| `groupBy` | string | no | ward (default), class, attending or none |
| `sort` | string | no | location (default), name, los or admitTime |
| `encounterState` | string | no | ACTIVE (default), OPEN or CLOSED |
| `q` | string | no | MRN, visit number, national id or name (en or ar) |
| `branchId` | string (uuid) | no | Branch when X-Branch-Id is not sent |
| `page` | integer | no | 0-based page |
| `size` | integer | no | Rows per page, 1-100, default 50 |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": {
    "folder": "MY",
    "content": [
      {
        "key": "MED",
        "label": {
          "en": "MED",
          "ar": "MED"
        },
        "count": 2,
        "rows": [
          {
            "patientRid": 1,
            "encounterRid": 1,
            "name": {
              "en": "Ahmed AL-RASHIDI",
              "ar": "أحمد الرشيدي"
            },
            "mrnDisplay": "0012 3456",
            "sex": "M",
            "ageDisplay": "54y",
            "patientClass": "IP",
            "encounterState": "OPEN",
            "location": {
              "ward": "MED",
              "bed": "12-B",
              "display": "MED 12-B"
            },
            "stay": {
              "label": "day",
              "value": "5"
            },
            "allergyStatus": "ALG_HIGH",
            "flags": [
              "I",
              "N"
            ],
            "tags": [
              {
                "code": "SIMILAR_NAME",
                "label": {
                  "en": "Similar name",
                  "ar": "اسم مشابه"
                }
              }
            ],
            "unread": true
          },
          {
            "patientRid": 4,
            "encounterRid": 7,
            "name": {
              "en": "Mona FAHAD",
              "ar": "Mona FAHAD"
            },
            "mrnDisplay": "0045 1200",
            "sex": "F",
            "ageDisplay": "71y",
            "patientClass": "IP",
            "encounterState": "CLOSED",
            "location": {
              "ward": "MED",
              "bed": "3-A",
              "display": "MED 3-A"
            },
            "stay": {
              "label": "out",
              "value": "2:10"
            },
            "allergyStatus": "ALG",
            "flags": [],
            "tags": [
              {
                "code": "CLOSED",
                "label": {
                  "en": "Closed",
                  "ar": "مغلق"
                }
              }
            ],
            "unread": false
          }
        ]
      },
      {
        "key": "NONE",
        "label": {
          "en": "No ward",
          "ar": "بدون جناح"
        },
        "count": 1,
        "rows": [
          {
            "patientRid": 3,
            "encounterRid": 5,
            "name": {
              "en": "Omar SALEH",
              "ar": "Omar SALEH"
            },
            "mrnDisplay": "0033 1000",
            "sex": "M",
            "ageDisplay": "1y",
            "patientClass": "ED",
            "encounterState": "OPEN",
            "stay": {
              "label": "time",
              "value": "0:30"
            },
            "allergyStatus": "NR",
            "flags": [],
            "tags": [],
            "unread": false
          }
        ]
      }
    ],
    "page": 0,
    "size": 50,
    "totalElements": 3,
    "totalPages": 1,
    "last": true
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


<a id="get-pmr-search"></a>
### Quick find by MRN, name (en or ar) or national id

`GET /api/v1/pmr/search`

Patients of the caller's tenant whose MRN or name (en or ar) contains q, or whose national id is q (q at least 3 characters; % and _ are plain characters), with or without an open encounter; at most 20 rows: exact MRN first, then patients on the board, then by name. Rows have the ListRow shape: encounterRid, patientClass and encounterState are null (location and stay left out) when the patient has no encounter that is open or closed in the last 24 hours (of the X-Branch-Id branch when sent); allergyStatus, flags and tags are always there.

| | |
|---|---|
| Permission | `PMR_READ` |
| Success | `200 OK` — envelope → `data`: [ListRow](#listrow)[] |

**Query parameters**

| Name | Type | Required | Meaning |
|---|---|---|---|
| `q` | string | no |  |

**Headers:** `X-Branch-Id` (optional): branch the user picked; `X-Tenant-Id`: platform admins only.

Response example:

```json
{
  "success": true,
  "code": 200,
  "message": "OK",
  "data": [
    {
      "patientRid": 1,
      "encounterRid": 1,
      "name": {
        "en": "Ahmed AL-RASHIDI",
        "ar": "أحمد الرشيدي"
      },
      "mrnDisplay": "0012 3456",
      "sex": "M",
      "ageDisplay": "54y",
      "patientClass": "IP",
      "encounterState": "OPEN",
      "location": {
        "ward": "MED",
        "bed": "12-B",
        "display": "MED 12-B"
      },
      "stay": {
        "label": "day",
        "value": "5"
      },
      "allergyStatus": "ALG_HIGH",
      "flags": [
        "I",
        "N"
      ],
      "tags": [
        {
          "code": "SIMILAR_NAME",
          "label": {
            "en": "Similar name",
            "ar": "اسم مشابه"
          }
        }
      ],
      "unread": true
    },
    {
      "patientRid": 12,
      "encounterRid": null,
      "name": {
        "en": "Ahmad AL-RASHID",
        "ar": "أحمد الراشد"
      },
      "mrnDisplay": "0098 7650",
      "sex": "M",
      "ageDisplay": "38y",
      "patientClass": null,
      "encounterState": null,
      "allergyStatus": "NR",
      "flags": [
        "N"
      ],
      "tags": [
        {
          "code": "SIMILAR_NAME",
          "label": {
            "en": "Similar name",
            "ar": "اسم مشابه"
          }
        }
      ],
      "unread": false
    }
  ],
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

### Folder

One folder of the list's folder pane: MY, WARD:&lt;code&gt;, PREADMIT, CLOSED_24H, NEW_RESULTS. highlight is only set on NEW_RESULTS (true when count &gt; 0).

| Field | Type |
|---|---|
| `key` | string |
| `label` | [I18nText](#i18ntext) |
| `count` | integer |
| `highlight` | boolean |

### ListPage

Paging counts rows; content holds the rows of this page in their groups, and each group's count is its size over every page.

| Field | Type |
|---|---|
| `folder` | string |
| `content` | [Group](#group)[] |
| `page` | integer |
| `size` | integer |
| `totalElements` | integer |
| `totalPages` | integer |
| `last` | boolean |

### ListRow

One two-line row of the patient list, every display value computed here. encounterRid, patientClass and encounterState are null for a search hit with no encounter on the board (open, or closed in the last 24 hours); location, stay and ageDisplay are left out when unknown. unread: results of the types the caller may read newer than they last marked seen.

| Field | Type |
|---|---|
| `patientRid` | integer |
| `encounterRid` | integer |
| `name` | [I18nText](#i18ntext) |
| `mrnDisplay` | string |
| `sex` | string |
| `ageDisplay` | string |
| `patientClass` | string |
| `encounterState` | string |
| `location` | PlateCard.Location |
| `stay` | PlateCard.Stay |
| `allergyStatus` | string |
| `flags` | string[] |
| `tags` | [Tag](#tag)[] |
| `unread` | boolean |

### I18nText

A display text in both UI languages. When only one language is recorded, the other repeats it, so the UI never shows an empty name.

| Field | Type |
|---|---|
| `en` | string |
| `ar` | string |

### Group

| Field | Type |
|---|---|
| `key` | string |
| `label` | [I18nText](#i18ntext) |
| `count` | integer |
| `rows` | [ListRow](#listrow)[] |

### Tag

SIMILAR_NAME (flag N), DECEASED, CLOSED.

| Field | Type |
|---|---|
| `code` | string |
| `label` | [I18nText](#i18ntext) |
