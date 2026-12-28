# Sunbird backend API documentation

Documentation of the Sunbird Core X backend (Spring Boot) for the frontend team: every endpoint
the backend exposes, with its permission, request, response, examples and errors.

> **Plan, decisions and questions for the business:** [plan/README.md](plan/README.md) (28 Dec 2026).

## Versions

| Version | Released | Contents | Status |
|---|---|---|---|
| [**v1.6**](v1.6/README.md) | 27 Dec 2026 | v1.5 + PMR vitals, diagnoses and appointments tabs, allergies, medications, patient details, ID verification, alerts, and the six action-bar writes (20) — 156 endpoints | **Current** — running on Render |
| [v1.5](v1.5/README.md) | 23 Dec 2026 | v1.4 + PMR list view, record tabs (summary, visits, results, orders), practitioners, preferences (10); day case, attending names, critical results by patient, `actionTaken` — 136 endpoints | Superseded by v1.6 (additive changes only) |
| [v1.4](v1.4/README.md) | 22 Dec 2026 | v1.3 + PMR context, board, banner (3); branch `plateCode`; patient `isDeceased` — 126 endpoints | Superseded by v1.5 (EMR `nationality` now needs `PMR_VIEW_NATIONALITY`) |
| [v1.3](v1.3/README.md) | 13 Dec 2026 | v1.2 + EMR orders, results, appointments (11) + FHIR reads for orders, results, observations, appointments, conditions (10) — 123 endpoints | Superseded by v1.4 (additive changes only) |
| [v1.2](v1.2/README.md) | 13 Dec 2026 | v1.1 + EMR ADT, vitals, diagnoses and patient by id (13) — 102 endpoints | Superseded by v1.3 (only `POST /fhir/Bundle` changed: it now applies Bundles) |
| [v1.1](v1.1/README.md) | 9 Dec 2026 | Core admin (72) + EMR patients, encounters, dashboard (10) + FHIR R4 for external systems (7) | Superseded by v1.2 (one behaviour change, see changelog) |
| [v1.0](v1.0/README.md) | 26 Oct 2026 | Core admin (72): auth, users, sessions, tenants, branches, groups, roles, modules, permissions, audit, security, dashboard | Superseded by v1.1 (all v1.0 endpoints unchanged) |

What changed between versions: [CHANGELOG.md](CHANGELOG.md).

## How the versions work

- Each `vX.Y/` folder is a full snapshot of the API at that release. Read the current one; older
  folders stay as a record and are not edited.
- A new folder is added when a backend release changes what the frontend can call (for example
  the next release will be `v1.7`). Every change is also listed in [CHANGELOG.md](CHANGELOG.md),
  and breaking changes are marked **BREAKING**.
- All versions share the base path `/api/v1`. A doc version is not a URL version: the server
  always runs the latest release.

## Open API gaps

Released `vX.Y/` folders document **only** what is currently deployed. Frontend-reported bugs,
clarifications, and missing capabilities against released versions are tracked in
[`GAPS.md`](GAPS.md).

Backend decides whether each item ships as a hotfix on the current version or in a new `vX.Y/`
release (with an entry in [CHANGELOG.md](CHANGELOG.md)), then moves it to **Resolved** under the
version it shipped in. Frontend should never treat open `New API` items in [`GAPS.md`](GAPS.md) as
live endpoints.

## Layout of a version folder

```
vX.Y/
  README.md              what is new, and a table of every endpoint with links
  integration-guide.md   rules shared by all endpoints (cookies, formats, errors, paging, ...)
  core/                  Core admin modules, one file per module
  emr/                   EMR modules for the screens (from v1.1)
  pmr/                   PMR (Patient Medical Record) modules for the screens (from v1.4)
  fhir/                  FHIR R4 for external systems (from v1.1)
  collection/            Bruno request collection (from v1.1)
```

## Servers

| | API | Swagger UI |
|---|---|---|
| Local | `http://localhost:8080/api/v1` | `http://localhost:8080/swagger-ui.html` |
| Render (shared test) | `https://sunbird-core-backend.onrender.com/api/v1` | `https://sunbird-core-backend.onrender.com/swagger-ui.html` |

Render's free plan sleeps after 15 minutes idle; the first request then takes about a minute.
Test logins are shared privately and are never stored in this repository.

## Source

Written by the backend team from the backend code (`zainaitriq/sunbird.core.backend`, `main`
as of 23 Dec 2026, merge of PR #82). If a document and the running API disagree, report it: the document is
wrong or the API has a bug, and either way the backend team fixes it.
