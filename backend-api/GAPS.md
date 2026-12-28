# Backend API — Open Gaps

> **Not deployed.** Items here are frontend-reported bugs, clarifications, and missing API
> capabilities found against a released version (current: [`v1.6`](v1.6/README.md)). Do not treat
> open `New API` items as live endpoints until they are released in a new `vX.Y/` folder and
> recorded in [`CHANGELOG.md`](CHANGELOG.md).

## How to use this file

- **Frontend / Frontend AI:** Log each gap under `Open — against vX.Y` (the current released
  version you tested against) with a `Type`:
  - `Bug` — server disagrees with what the current `vX.Y` docs already specify (can ship as a hotfix).
  - `Clarification` — field meaning or scope needs confirmation from backend.
  - `New API` — new field or endpoint needed in a future release.
- **Backend / Backend AI:** Decide whether each item ships as a hotfix on the current version or in
  a new `vX.Y` release. Once resolved and deployed, update `vX.Y/` + [`CHANGELOG.md`](CHANGELOG.md)
  (when the contract changes) and move the item to **Resolved** under the version it shipped in.

---

## Live test data on Render (28 Dec 2026)

For live verification, the backend team created these patients on Render through the API
(tenant `AR-MED-001`, branch `MAI`; script `doc/frontend/test-data/seed-pmr-test-data.ps1` in the
backend repo). Use quick find with the MRN, or the board.

| MRN | patientRid | Shows | Gaps |
|---|---|---|---|
| `MRN-CRIT-12281150` | 11 | Inpatient (WARD-A): an open critical result (potassium 6.8 HH), an acknowledged one with action taken (glucose 2.1 LL), NEWS2 scored from a full vitals set, active **high** allergy (penicillin), a medication, alert F, ID verified, attending name | 002, 003, 004, 007, 008, 011, 017, 019, 022 |
| `MRN-DC-12281150` | 12 | Day case (ENDOSCOPY, class `DC`), NKDA statement, alerts V (VIP) and I | 002, 004, 012 |
| `MRN-READM-12281150` | 13 | Two inpatient stays (discharged yesterday, readmitted today): readmission flag; diagnoses, orders and results on both stays | 006, 009, 010, 018, 020 |
| `MRN-EDRET-12281150` | 14 | Emergency visit finished, then a new emergency visit: ED return within 72 h | 009 |
| `MRN-DEAD-12281150` | 15 | Discharged with disposition `expired`: deceased banner, actions blocked | 004 |

Nationality (GAP-013): every patient has a nationality. A user without `PMR_VIEW_NATIONALITY`
(for example a NURSE of the tenant) sees `nationality: null`; that login is shared privately.
The frontend is also on Render: `https://sunbird-frontend.onrender.com` (same-origin `/api`).

## Open (current release: v1.6)

| ID | Type | Module / Screen | Topic | Status |
|---|---|---|---|---|
| [GAP-014](#gap-014) | New API | PMR / S18 | Late entry documentation on closed encounters | Answered — PMR sprint 4 |
| [GAP-015](#gap-015) | New API | PMR / S15 | Lab and radiology order catalogue lookup | Answered — waiting for business input |
| [GAP-016](#gap-016) | New API | PMR / S16 | Ward/room/bed location catalogue and cross-branch transfer | Answered — waiting for business input |
| [GAP-023](#gap-023) | New API | PMR / S13 Coverage | Patient coverage and pre-authorisations | Answered — deferred (NPHIES phase) |
| [GAP-024](#gap-024) | New API | PMR / S14 Audit | Patient-scoped clinical audit history | Answered — PMR sprint 4 |
| [GAP-026](#gap-026) | Clarification | PMR / Patient Board | Saving the last Patient Board view (Cards or List) | Answered — next release |
| [GAP-027](#gap-027) | New API | PMR / Patient List (folders) | "All patients" folder for the Patient List | Answered — next release |

<a id="gap-014"></a>
### GAP-014 — Late entry documentation on closed encounters

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S18 Late Entry Dialog & Action Bar
- **Current:** Clinical writes on a `FINISHED` or `CANCELLED` encounter return `409 ENCOUNTER_CLOSED`
  with no late-entry endpoint or `ENCOUNTER:LATE_ENTRY` permission in `v1.3`.
- **What is needed:** An endpoint (Blueprint §6.4: `POST /encounters/{id}/late-entries`) accepting
  `action` (`NEW_ORDER`, `RECORD_VITALS`, `ADD_DIAGNOSIS`, `RECORD_ALLERGY`), a mandatory `reason`
  (≥ 10 characters, else `422 LATE_ENTRY_REASON_REQUIRED`), and the action payload, guarded by an
  explicit late-entry permission.
- **Constraint:** Until available, the action bar renders the "Late entry (reason required)" button
  disabled on closed encounters.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 4**: `POST /pmr/encounters/{rid}/late-entries`
  (action + reason ≥ 10 characters → 422 `VALIDATION_FAILED` otherwise, the action's payload),
  guarded by `ENCOUNTER_LATE_ENTRY` (already in v1.4). The banner already returns
  `LATE_ENTRY` in `availableActions` only for closed encounters and users with that permission;
  keep the button disabled until the endpoint ships.

<a id="gap-015"></a>
### GAP-015 — Lab and radiology order catalogue lookup

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S15 New Order Dialog
- **Current:** `POST /emr/orders` in [`v1.3/emr/07-orders.md`](v1.3/emr/07-orders.md) requires
  `serviceCode` (LOINC) and `serviceName`, but `v1.3` has no order catalogue search endpoint.
- **What is needed:** A search/list endpoint for the tenant's orderable lab tests and radiology
  studies returning display name, `serviceCode`, default specimen/body site, and category.
- **Constraint:** Until available, the New Order dialog requires manual entry of `serviceName` and
  `serviceCode`.
- **Backend answer (23 Dec 2026):** Agreed. Technical plan: a tenant catalogue of orderable services, coded in
  LOINC (lab) and the LOINC/RSNA radiology playbook, with display `{ en, ar }`, category,
  default specimen or body site, searchable by name or code. **Waiting for Alaa** for the
  catalogue contents per tenant; scheduled once she provides them.

<a id="gap-016"></a>
### GAP-016 — Ward/room/bed location catalogue and cross-branch transfer

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S16 Transfer Dialog
- **Current:** `POST /emr/adt/transfer` in [`v1.3/emr/04-adt.md`](v1.3/emr/04-adt.md) accepts
  free-text `toWard`, `toRoom`, `toBed` strings and has no `toBranchId` field or ward/bed lookup
  endpoint.
- **What is needed:** A location/ward/bed lookup endpoint per branch, and confirmation (or field
  addition) for transferring a patient across branches (`toBranchId`).
- **Constraint:** Until available, the Transfer dialog uses free-text ward, room, and bed inputs
  within the current branch.
- **Backend answer (23 Dec 2026):** Agreed. Technical plan: a location catalogue per branch as FHIR Location
  (ward → room → bed, with bed status), and `toBranchId` on transfer if allowed. **Waiting for
  Alaa** on whether a transfer may cross branches (business rule) and the ward/room/bed list
  per branch; keep free text until then.
- **v1.6 note (27 Dec 2026):** The PMR transfer (`POST /pmr/encounters/{encounterRid}/transfer`,
  [10-actions](v1.6/pmr/10-actions.md)) takes free-text `toWard`, `toRoom`, `toBed` and an optional
  `toBranchId`, which must be the encounter's own branch for now (another branch: 422). This
  stays open for the location catalogue and the cross-branch rule.

<a id="gap-023"></a>
### GAP-023 — Patient coverage and pre-authorisations

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S13 Coverage
- **Current:** The v1.3 EMR API has no patient coverage endpoint. The PMR blueprint calls for payer,
  policy, eligibility, and pre-authorisation information.
- **What is needed:** A permission-protected patient coverage endpoint exposing policy/payer details,
  coverage validity, eligibility state and timestamp/source, and pre-authorisations with their
  statuses.
- **Constraint:** The frontend will show coverage as unavailable until the API returns it; it will
  not infer eligibility or coverage from other patient fields.
- **Backend answer (23 Dec 2026):** Deferred to the **NPHIES phase** (backend decision 11): coverage and
  pre-authorisation depend on NPHIES eligibility, which needs the external-system integration
  first. Show coverage as unavailable until then.
- **Frontend progress:** The Coverage tab shows explicit unavailable states for eligibility,
  policy and pre-authorisations. The API gap remains open.

<a id="gap-024"></a>
### GAP-024 — Patient-scoped clinical audit history

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S14 Audit
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) exposes a patient change log for
  profile changes only. The general [`v1.3/core/10-audit.md`](v1.3/core/10-audit.md) list is not
  patient-scoped and does not provide a patient-specific clinical record history. The PMR Audit tab
  calls for who viewed or changed the record and when.
- **What is needed:** A permission-protected, paged patient-scoped audit history for relevant record
  views and clinical changes, including actor, event, timestamp, and affected record. Define whether
  a patient-scoped export is supported.
- **Privacy constraint:** Do not retrieve the tenant-wide audit list and filter it in the browser to
  build an individual patient's history.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 4**: `GET /pmr/patients/{rid}/audit`, paged,
  patient-scoped (record views, which v1.4 already records as VIEW_RECORD, and clinical
  changes), actor, event, time, affected record; admin only. No export in the first version.
- **Frontend progress:** The Audit tab displays patient profile changes only; it does not present
  the tenant-wide Admin Audit Log as a patient-scoped clinical history. The API gap remains open.

<a id="gap-026"></a>
### GAP-026 — Saving the last Patient Board view (Cards or List)

- **Type:** `Clarification` · **Status:** `Answered` · **Found in:** `v1.5` · **Module / Screen:** PMR / Patient Board
- **Current:** The PMR nav link opens the board view (Cards or List) the user used last.
  `PUT /api/v1/pmr/me/preferences` saves `UiPreferences`, but `density` only accepts
  `rows | table`, so it cannot record a Cards choice. The frontend saves the last view in the
  browser's `localStorage` instead, so it is not kept across devices.
- **What is needed:** Confirm how the last view should be saved: add `cards` to
  `UiPreferences.density`, or add a field such as `boardView: 'cards' | 'list'`. Either way, it
  should be returned in `/pmr/context` with the other preferences.
- **Frontend follow-up:** Once released, read and write the server preference and remove the
  `localStorage` fallback.
- **Backend answer (28 Dec 2026):** A new preference field `boardView` = `cards` | `list` (default
  `cards`), saved with `PUT /pmr/me/preferences` like the other fields (send the `version`) and
  returned in `/pmr/context` under `preferences`. Any other value is 422. It is a separate field,
  not a `density` value: `density` stays how rows look inside the list. Built and tested in backend
  PR #88; documented in the next docs release once it is merged.

<a id="gap-027"></a>
### GAP-027 — "All patients" folder for the Patient List

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.5` · **Module / Screen:** PMR / Patient List (folders)
- **Current:** `GET /api/v1/pmr/list` requires `folder`. The documented values are
  `MY | WARD:<code> | PREADMIT | CLOSED_24H | NEW_RESULTS`, and `MY` only returns encounters
  where the caller is the attending. A user who is not attending any patient sees an empty
  "My patients" folder, and the List view has no way to show all of the tenant's patients the
  way the Cards view does.
- **What is needed:** Add an `ALL` folder to `GET /pmr/folders` and `GET /pmr/list`. It should
  return every board row in the caller's scope, with the same filters and counts as
  `GET /pmr/board` (`encounterState=ACTIVE` by default). Alternatively, confirm that `MY`
  should return all patients.
- **Frontend follow-up:** Once released, show the new folder and make it the List view's default
  folder (it is `MY` today).
- **Backend answer (28 Dec 2026):** A new folder `ALL`, listed first in `GET /pmr/folders` and
  always present (label "All patients" / "جميع المرضى"). `GET /pmr/list?folder=ALL` returns every
  board row in your scope (tenant, and branch when sent), the same rows as `GET /pmr/board`, with
  the same `encounterState` (default `ACTIVE`), `q`, `groupBy`, `sort` and paging. `MY` keeps its
  meaning (you are the attending). Built and tested in backend PR #88; documented in the next docs
  release once it is merged.

---

## Resolved

**Frontend verification (23 Dec 2026):** Read-only Render checks used a platform-admin account and
an explicitly selected test tenant. Summary and critical-result responses were sampled across ten
matching test records; the frontend and API were inspected in detail for two records. No clinical
writes were submitted. The focused frontend suite passed 67 tests, including mocked cases; these
tests do not establish live behavior. The entries below distinguish observed cases from remaining
verification.

### v1.6 (27 Dec 2026)

| ID | Type | Module / Screen | Topic | Verified |
|---|---|---|---|---|
| [GAP-019](#gap-019) | New API | PMR / S09 Vitals | Patient-level vitals and date-range filtering | Frontend implemented and mock-tested; live verification pending |
| [GAP-020](#gap-020) | New API | PMR / S10 Diagnoses | Diagnosis history across encounters | Frontend implemented and mock-tested; live verification pending |
| [GAP-021](#gap-021) | New API | PMR / S11 Appointments | Patient appointment history and server-side filtering | Frontend implemented and mock-tested; live verification pending |
| [GAP-022](#gap-022) | New API | PMR / S12 Allergies & Medications | Patient medication list | Not yet verified; frontend medication work deferred |
| [GAP-025](#gap-025) | Clarification | PMR / S05, S09–S12 | Deployed PMR Swagger and versioned docs differ | Not yet verified by frontend |

<a id="gap-019"></a>
#### GAP-019 — Patient-level vitals and date-range filtering

- **Resolved in:** `v1.6` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S09 Vitals
- **Current:** [`v1.3/emr/05-vitals.md`](v1.3/emr/05-vitals.md) lists readings for one encounter and
  accepts no date-range filters. The PMR Vitals tab shows patient trends; the frontend currently
  selects an encounter and filters the readings returned for that encounter.
- **What is needed:** A paged patient-level vitals endpoint with encounter references and `from` /
  `to` filters so trend ranges can cover the patient's history without loading unrelated readings.
- **Constraint:** The frontend will not present a selected encounter's trend as a patient-wide trend.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 3**: `GET /pmr/patients/{rid}/vitals` with the
  latest grid and trend series across encounters, `from`/`to` filters.
- **Released (27 Dec 2026):** `GET /pmr/patients/{patientRid}/vitals?from=&to=&encounterRid=` ([06-history-tabs](v1.6/pmr/06-history-tabs.md#get-pmr-patients-patientrid-vitals)): every encounter of the patient, default the last 7 days, at most 90 (422 beyond), `latest` grid and `series` points each with its `encounterRid`, NEWS2 per time point.
- **Frontend progress:** Patient-wide 72-hour and 7-day trends use this endpoint. Encounter NEWS2
  uses a server-calculated 24-hour window ending now for open encounters or at the latest
  recorded vital for closed encounters. Request and UI tests use mocks; populated live cases
  have not been verified.

<a id="gap-020"></a>
#### GAP-020 — Diagnosis history across encounters

- **Resolved in:** `v1.6` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S10 Diagnoses
- **Current:** [`v1.3/emr/06-diagnoses.md`](v1.3/emr/06-diagnoses.md) lists diagnoses for one encounter.
  Existing [GAP-010](#gap-010) requests active diagnoses for the S05 summary; it does not provide
  the S10 history of active and resolved diagnoses across visits. The frontend currently requires
  selecting each encounter.
- **What is needed:** A paged patient-level diagnosis history, including each diagnosis' encounter
  and status, with a status filter.
- **Constraint:** The S10 history will not be represented as complete based on a single encounter.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 3**: `GET /pmr/patients/{rid}/diagnoses`, paged
  history across encounters with status filter (see also GAP-010).
- **Released (27 Dec 2026):** `GET /pmr/patients/{patientRid}/diagnoses?status=` ([06-history-tabs](v1.6/pmr/06-history-tabs.md#get-pmr-patients-patientrid-diagnoses)): paged history across encounters, newest first, each with `encounterRid`, status and `recordedByDisplay`. Without `status`, everything except entered-in-error.
- **Frontend progress:** The Diagnoses tab uses patient-wide history and server-side status
  filtering, with a read-only encounter view for selected closed visits. UI tests use mocks;
  live verification of the patient-level history remains pending.

<a id="gap-021"></a>
#### GAP-021 — Patient appointment history and server-side filtering

- **Resolved in:** `v1.6` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S11 Appointments
- **Current:** [`v1.3/emr/09-appointments.md`](v1.3/emr/09-appointments.md) only lists today's UTC
  appointments and has no patient filter. The frontend must download the tenant's schedule and
  filter it by patient, and cannot show the patient's past or future appointments.
- **What is needed:** A paged patient-level appointment list with upcoming/past, date-range, and
  status filters, restricted to the requested patient by the server.
- **Privacy constraint:** Do not require the browser to retrieve other patients' appointment data
  in order to render one patient's record.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 3**: `GET /pmr/patients/{rid}/appointments`
  (upcoming/past, date range, status), filtered by the server.
- **Released (27 Dec 2026):** `GET /pmr/patients/{patientRid}/appointments?when=&from=&to=&status=` ([06-history-tabs](v1.6/pmr/06-history-tabs.md#get-pmr-patients-patientrid-appointments)): only this patient, filtered by the server; `when` = upcoming (default) / past / all; `status` is FHIR Appointment.status (SCHEDULED and MODIFIED → `booked`, CANCELLED → `cancelled`).
- **Frontend progress:** The Appointments tab uses patient-scoped upcoming/past queries with
  optional status and inclusive UTC date filters on every page. The calendar prevents inverted
  date ranges. Request and UI tests use mocks; live verification of the patient-level history
  and filters remains pending.

<a id="gap-022"></a>
#### GAP-022 — Patient medication list

- **Resolved in:** `v1.6` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S12 Allergies & Medications
- **Current:** The v1.3 EMR API has no patient medication-list endpoint. The PMR blueprint calls for
  current medications, but the frontend cannot verify whether any are active.
- **What is needed:** A permission-protected, patient-level medication list with medication name,
  dose, route, frequency, status, and relevant start/stop dates.
- **Clinical safety constraint:** The frontend will not equate missing medication data with no active
  medications.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 3**: `GET /pmr/patients/{rid}/medications`
  (`MEDICATION_READ`, already in v1.4): FHIR MedicationStatement with drug name and code,
  dose with UCUM unit, route, frequency, status, start/end. Missing data is reported as such,
  never as "no medications".
- **Released (27 Dec 2026):** `GET /pmr/patients/{patientRid}/medications?status=` ([08-medications](v1.6/pmr/08-medications.md)), plus `POST` to record and `PATCH /pmr/medications/{medicationRid}` to change (new permission `MEDICATION_CREATE`: sign in again). An empty list means nothing is recorded, not "no medications".
- **Frontend scope:** All medication work is out of scope for now, including further verification of the existing read view and medication recording or updates. This does not change the backend's resolved status or defer allergy work.

<a id="gap-025"></a>
#### GAP-025 — Deployed PMR Swagger and versioned docs differ

- **Resolved in:** `v1.6` · **Type:** `Clarification` · **Status:** `Resolved` · **Found in:** `v1.5` · **Module / Screen:** PMR / S05, S09–S12
- **Current:** [Render's PMR Swagger](https://sunbird-core-backend.onrender.com/api-docs/pmr) documents
  patient vitals, diagnosis and appointment history, medication reads and writes, dedicated allergy
  reads and writes, identity verification, and manual flag operations. These operations are not
  listed in the checked-in v1.5 contract or [changelog](CHANGELOG.md). This includes the APIs in
  [GAP-019](#gap-019) through [GAP-022](#gap-022) and follow-ups to
  [GAP-002](#gap-002) through [GAP-004](#gap-004).
- **What is needed:** Confirm the release version for these operations, publish the matching
  versioned contracts and changelog, and reconcile the affected gap entries with the release.
- **Scope:** This is a documentation discrepancy, not a request for new endpoints or a claim
  that the frontend has verified every operation against live data.
- **Released (27 Dec 2026):** All the operations Swagger showed are released and documented in [v1.6](v1.6/README.md) (PMR sprint 3, parts A and B), with the [CHANGELOG](CHANGELOG.md) entry and the points where they differ from the PMR OpenAPI v1.0 contract. GAP-019 to GAP-022 are resolved in this section; GAP-002 to GAP-004 have v1.6 follow-ups.

### v1.5 (23 Dec 2026)

| ID | Type | Module / Screen | Topic | Verified |
|---|---|---|---|---|
| [GAP-006](#gap-006) | New API | PMR / S05 | List results by patient or encounter | Partial: live results matched the UI for one visit; multi-visit and mark-seen behavior not verified live |
| [GAP-007](#gap-007) | New API | PMR / S05 | Filter critical results by patient | Partial: live scoped requests returned no critical results; nonempty results and isolation covered by mocks only |
| [GAP-008](#gap-008) | New API | PMR / S05 | NEWS2 early warning score and band | Partial: insufficient-data state verified live; scored case covered by mocks only |
| [GAP-009](#gap-009) | New API | PMR / S05 | Readmission (30 days) and ED return (72 h) flags | Partial: negative flags verified live; positive cases covered by mocks only |
| [GAP-010](#gap-010) | New API | PMR / S05 | Active diagnoses across all of a patient's visits | Partial: diagnoses displayed live for one visit; cross-visit case covered by mocks only |
| [GAP-011](#gap-011) | Clarification | PMR / S05 | Display name for attending provider IDs | Partial: legacy free-text attending displayed live; practitioner-name resolution covered by mocks only |
| [GAP-012](#gap-012) | Clarification | PMR / S05 | How a day case (DC) is identified | Partial: DC filter returned successfully but no live day cases; DC rendering covered by mocks only |
| [GAP-013](#gap-013) | Clarification | PMR / S05 | Permission that controls nationality visibility | Not verified live: no restricted-role session was available to check API redaction |
| [GAP-017](#gap-017) | Clarification | PMR / S05, S19 | Critical result acknowledgement `actionTaken` note | Mocked request and UI tests only; live acknowledgement and note persistence not verified |
| [GAP-018](#gap-018) | New API | PMR / S08 Orders | Patient-level orders across encounters | Partial: live orders matched the UI for one visit; multi-visit behavior covered by mocks only |

<a id="gap-006"></a>
#### GAP-006 — List results by patient or encounter

- **Resolved in:** `v1.5` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Orders and results card
- **Current:** [`v1.3/emr/08-results.md`](v1.3/emr/08-results.md) can read one result by `rid` and list
  unacknowledged critical results. It cannot list a patient's or an encounter's results, and orders
  do not return the `rid` of their result.
- **What is needed:** A paged list of results with their observations for a patient or an encounter,
  newest first, and a way to get the count of new abnormal results shown on the card.
- **Constraint:** Return only the types the caller may read (`LABORATORY_READ`, `RADIOLOGY_READ`), as
  the existing lists do. Until then the card shows "Recent results: Not available yet".
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 2**: `GET /pmr/patients/{rid}/results` (lab and
  radiology with observations, critical and abnormal first, newest first, only the types the
  caller may read) and the "new results" count per user (`POST /pmr/patients/{rid}/results/seen`
  clears it; the board already returns `newResults`).
- **Released (23 Dec 2026):** `GET /pmr/patients/{patientRid}/results` ([05-record-tabs](v1.5/pmr/05-record-tabs.md)): across encounters (or `encounterRid=`), `category`, `abnormalOnly`, critical then abnormal then newest, per-user `unread`; `POST …/results/seen` clears it.

<a id="gap-007"></a>
#### GAP-007 — Filter critical results by patient

- **Resolved in:** `v1.5` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Safety and alerts card
- **Current:** `GET /emr/results/critical` in [`v1.3/emr/08-results.md`](v1.3/emr/08-results.md) accepts
  only `page` and `size`, and returns unacknowledged critical results for the whole tenant.
- **What is needed:** A patient filter (for example `patientRid`) on this endpoint, or an equivalent
  patient-level list.
- **Privacy and safety constraint:** To show one patient's critical results, the browser must download
  other patients' results every 60 seconds and discard them. It reads at most 500 rows, so on a longer
  list the page can only say that not all critical results could be checked.
- **Backend answer (23 Dec 2026):** Agreed, it is a privacy issue. Fixed in the next backend hotfix: optional
  `patientRid` on `GET /emr/results/critical` (only that patient's unacknowledged critical
  results, same permissions). The PMR results tab (sprint 2) also lists them per patient.
- **Released (23 Dec 2026):** `GET /emr/results/critical?patientRid=` ([08-results](v1.5/emr/08-results.md)): only that patient's unacknowledged critical results. The PMR Summary also lists them in `safety.criticalUnacknowledged`.

<a id="gap-008"></a>
#### GAP-008 — NEWS2 early warning score and band

- **Resolved in:** `v1.5` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Latest vitals card
- **Current:** [`v1.3/emr/05-vitals.md`](v1.3/emr/05-vitals.md) returns individual vital signs with flags,
  but no early warning score.
- **What is needed:** The NEWS2 score, its band (low, medium, high) and the time it applies to, with an
  explicit state for when there are not enough readings to calculate it.
- **Clinical safety constraint:** The PMR blueprint assigns this calculation to the backend. Frontend
  will not calculate or estimate it, and shows "NEWS2: Not available yet".
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 2** in the summary (`GET /pmr/patients/{rid}/summary`):
  NEWS2 (Royal College of Physicians NEWS2, scale 1 for SpO2) computed by the backend from the
  latest LOINC vitals, with `score`, `band` (low | low-medium | medium | high), `calculatedAt`,
  and an explicit `insufficientData` state listing the missing parameters. Keep "Not available
  yet" until then.
- **Released (23 Dec 2026):** Summary `earlyWarning` ([05-record-tabs](v1.5/pmr/05-record-tabs.md)): NEWS2 (RCP 2017, SpO2 scale 1) with `score`, `band`, `calculatedAt`, per-parameter points; when a parameter is missing, `score`/`band` are null and `insufficientData` lists what is missing. Never estimated.
- **Frontend progress:** Summary shows the server-calculated score and insufficient-data state;
  the Vitals tab also displays encounter-scoped server NEWS2. Scored encounter cases are
  covered by mocks only, not verified live.

<a id="gap-009"></a>
#### GAP-009 — Readmission (30 days) and ED return (72 h) flags

- **Resolved in:** `v1.5` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Visit history card
- **Current:** [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) lists a patient's encounters without
  these flags. The PMR blueprint names them `readmission30d` and `edReturn72h`.
- **What is needed:** Both flags for the patient's current visit, with the rule used to set each one.
- **Constraint:** Frontend will not derive these from visit dates. The tags stay hidden until supplied.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 2** in the summary: `readmission30d` (an inpatient
  admission within 30 days of a previous inpatient discharge, any branch of the tenant) and
  `edReturn72h` (an emergency visit within 72 hours of a previous emergency visit that ended
  without admission). The response states the previous encounter each flag is based on.
- **Released (23 Dec 2026):** Summary `visitHistory.readmission30d` / `edReturn72h` with `readmissionOf` / `edReturnOf` (the previous `encounterRid`), tenant-wide.

<a id="gap-010"></a>
#### GAP-010 — Active diagnoses across all of a patient's visits

- **Resolved in:** `v1.5` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Active diagnoses card
- **Current:** [`v1.3/emr/06-diagnoses.md`](v1.3/emr/06-diagnoses.md) lists diagnoses for one encounter only.
- **What is needed:** A patient-level list of diagnoses that can be filtered to active ones, including
  the encounter each one was recorded in.
- **Clinical safety constraint:** A long-term condition recorded at an earlier visit does not appear
  today, so the card is labelled "this encounter" and must not be read as the full problem list.
- **Backend answer (23 Dec 2026):** Planned: active diagnoses across visits in the **PMR sprint 2** summary, and
  the full history (S10, GAP-020) in **PMR sprint 3**, each with its encounter.
- **Released (23 Dec 2026):** Summary `activeDiagnoses`: every ACTIVE diagnosis across encounters, newest first, each with `encounterRid`; `display` is `{ en, ar }`. The full history tab stays GAP-020 (PMR sprint 3).

<a id="gap-011"></a>
#### GAP-011 — Display name for attending provider IDs

- **Resolved in:** `v1.5` · **Type:** `Clarification` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner and Current encounter card
- **Current:** `attendingProvider` ([encounters](v1.3/emr/02-encounters.md)) and `attendingProviderId`
  ([admissions](v1.3/emr/04-adt.md)) hold an ID such as `DR001`. The design shows a name ("Dr. Khalid").
- **What is needed:** Confirm how to get the provider's name from the ID. If there is no way today, add
  the display name (English and Arabic) to both responses.
- **Constraint:** Frontend shows the ID as received until then.
- **Backend answer (23 Dec 2026):** Backend decision: the attending provider becomes a reference to a user
  (`core.users`, a user with a clinical role, as FHIR `Practitioner`). EMR encounter and
  admission responses and the PMR keep the id and add `attendingDisplay { en, ar }`. Today's
  free-text ids such as `DR001` that match no user keep the id as the display. Ships with **PMR
  sprint 2**.
- **Released (23 Dec 2026):** `attendingDisplay { en, ar }` on EMR encounter / ADT responses, the PMR board, banner, visits and summary; attendings are stored as the practitioner's user id, older free text is shown as is. Picker: `GET /pmr/practitioners` ([06-practitioners](v1.5/pmr/06-practitioners.md)).

<a id="gap-012"></a>
#### GAP-012 — How a day case (DC) is identified

- **Resolved in:** `v1.5` · **Type:** `Clarification` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner and Visit history card
- **Current:** `patientClass` in [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) has no day-case
  value. The PMR blueprint shows DC as its own class, taken from HL7 PV1-18 (Patient Type).
- **What is needed:** Confirm which field and value mark a day case (for example `encounterType`), or
  add one.
- **Constraint:** Until confirmed, the DC count is hidden and a day case is counted under whatever
  `patientClass` it was given.
- **Backend answer (23 Dec 2026):** Backend decision: day case is HL7 PV1-18 Patient Type. Encounters and
  registrations get an optional `patientType` (`DC` = day case); FHIR Encounter.class maps it
  to v3 `SS` (short stay). The PMR shows class `DC` when `patientType = DC`, otherwise from
  `patientClass` as now. Ships with **PMR sprint 2**; until then `DC` counts are 0.
- **Released (23 Dec 2026):** `patientType` (`DC` = day case, HL7 PV1-18) on `POST /emr/encounters`, `/emr/adt/register`, `/emr/adt/admit` and their responses; the PMR shows class `DC` (board counts, plates, visits); FHIR Encounter.class `SS`.

<a id="gap-013"></a>
#### GAP-013 — Permission that controls nationality visibility

- **Resolved in:** `v1.5` · **Type:** `Clarification` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) returns `nationality` to every caller with
  `PATIENT_MGMT_READ`. The PMR blueprint limits it to users with `PMR:VIEW_NATIONALITY` (Registration
  and Admin), which is not a v1.3 permission. The role list is still an open decision (O6).
- **What is needed:** Confirm who may see nationality, and the permission code that controls it.
- **Privacy constraint:** The backend should omit the value for callers without that permission, because
  hiding it only in the UI still sends it to the browser. Today everyone who can open the record sees it.
- **Backend answer (23 Dec 2026):** Who may see nationality: **Registration (RECEPTIONIST) and Admin**, through
  `PMR_VIEW_NATIONALITY` (in v1.4). The PMR board and banner already omit it for everyone
  else. The EMR patient endpoints still return it to every reader: fixed in the next backend
  hotfix (`nationality` is `null` without `PMR_VIEW_NATIONALITY`; writes unchanged).
- **Released (23 Dec 2026):** EMR patient responses and the patient change log return `nationality: null` unless the caller has `PMR_VIEW_NATIONALITY` (RECEPTIONIST, TENANT_ADMIN) or is a platform admin — the same rule as the PMR board and banner. **Behaviour change** for other roles.

<a id="gap-017"></a>
#### GAP-017 — Critical result acknowledgement `actionTaken` note

- **Resolved in:** `v1.5` · **Type:** `Clarification` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Safety Card & S19 Acknowledge Dialog
- **Current:** `POST /emr/results/{rid}/acknowledge` in [`v1.3/emr/08-results.md`](v1.3/emr/08-results.md)
  takes no request body and stores only `acknowledgedAt` and `acknowledgedBy`. Blueprint §6.5 (S19)
  also records `actionTaken` for JCI traceability.
- **What is needed:** Confirm whether `actionTaken` will be added to the acknowledge request and
  response, or whether body-less acknowledgement is the intended contract.
- **Constraint:** Frontend will match the confirmed contract before adding the `actionTaken` field.
- **Backend answer (23 Dec 2026):** Yes, `actionTaken` is part of the contract (JCI traceability). The column
  exists since v1.4; the next backend hotfix accepts an optional body
  `{ "actionTaken": "..." }` (≤ 500 characters) on `POST /emr/results/{rid}/acknowledge` and
  returns `acknowledgedActionTaken`. A body-less call keeps working.
- **Released (23 Dec 2026):** `POST /emr/results/{rid}/acknowledge` takes an optional `{ "actionTaken" }` (≤ 500 characters, 422 if longer); every result response returns `acknowledgedActionTaken`. A call without a body still works.

<a id="gap-018"></a>
#### GAP-018 — Patient-level orders across encounters

- **Resolved in:** `v1.5` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S08 Orders
- **Current:** [`v1.3/emr/07-orders.md`](v1.3/emr/07-orders.md) lists orders for one encounter at a time.
  The PMR Orders tab is a patient-level history; the frontend currently requires selecting each
  encounter to see its orders.
- **What is needed:** A paged patient-level orders endpoint covering all encounters, with the
  encounter reference on each order and server-side status/date filters. Preserve the existing
  per-order-type permission filtering.
- **Constraint:** The UI will not imply that one encounter's order list is the patient's complete
  order history.
- **Backend answer (23 Dec 2026):** Planned for **PMR sprint 2**: `GET /pmr/patients/{rid}/orders`, paged,
  across encounters, each with its encounter, status and date filters, same LAB/RAD permission
  filtering.
- **Released (23 Dec 2026):** `GET /pmr/patients/{patientRid}/orders` ([05-record-tabs](v1.5/pmr/05-record-tabs.md)): across encounters, `status`, `from`, `to`, `encounterRid`, paged, newest first, LAB/RAD by permission.

### v1.4 (22 Dec 2026)

| ID | Type | Module / Screen | Topic | Verified |
|---|---|---|---|---|
| [GAP-001](#gap-001) | Clarification | PMR / S05 | Branch plate code (`facilityCode` vs `branchPlateCode`) | Live banner displayed the returned branch plate code |
| [GAP-002](#gap-002) | New API | PMR / S05 | Patient allergies and allergy status | Partial: NKA and NR observed live; NKDA and active allergy states not verified live |
| [GAP-003](#gap-003) | New API | PMR / S05 | Patient ID verification state | Partial: unverified status displayed live; verified state covered by mocks only |
| [GAP-004](#gap-004) | New API | PMR / S05 | Deceased status and non-VIP clinical alerts | Partial: non-deceased status observed live; deceased and non-VIP alert states not verified live |

<a id="gap-001"></a>
#### GAP-001 — Branch plate code (`facilityCode` vs `branchPlateCode`)

- **Resolved in:** `v1.4` · **Type:** `Clarification` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) returns `facilityCode` on
  `EncounterResponse`.
- **What is needed:** Confirm whether `facilityCode` represents the branch plate code shown in the
  S05 banner, or expose a dedicated branch plate code field if they differ.
- **Note:** The same doc says `facilityCode` defaults to the branch code when an encounter is created.
  The open question is whether that code is the short plate code in the blueprint (for example `OLY`).
- **Constraint:** Frontend will not assume `facilityCode` equals `branchPlateCode` until confirmed.
- **Backend answer (23 Dec 2026):** Resolved in [v1.4](v1.4/README.md). They differ: `facilityCode` is the
  facility code sent when an encounter is opened (default: the branch code). The plate code is
  the new optional `plateCode` on branches ([v1.4/core/05-branches.md](v1.4/core/05-branches.md)),
  3 upper-case letters unique per tenant; existing branches got a default that admins can
  change. The PMR returns it as `classChip.branchPlateCode` (banner) and on plate cards, and
  `/pmr/context` lists each branch with its plate code.

<a id="gap-002"></a>
#### GAP-002 — Patient allergies and allergy status

- **Resolved in:** `v1.4` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** No allergy field on [`PatientResponse`](v1.3/emr/01-patients.md) and no EMR allergy
  endpoint.
- **What is needed:** Expose patient allergy items (substance, criticality/severity, reaction if
  applicable) and an explicit allergy status so the S05 banner can render allergy chips accurately.
- **Clinical safety constraint:** The API must distinguish between:
  1. Confirmed **No Known Allergies (NKA)**,
  2. **Not recorded / not yet assessed**, and
  3. **Known allergies** (list of items).
  Frontend must never infer NKA from an empty or missing list.
- **Backend answer (23 Dec 2026):** Resolved for the S05 banner in [v1.4](v1.4/pmr/03-banner.md): `allergies`
  (FHIR AllergyIntolerance: `substance` coded in SNOMED CT, `type`, `category`, `criticality`,
  `clinicalStatus`, `verificationStatus`, `reaction`, `reactionSeverity`) and `allergyStatus`:
  `ALG_HIGH`, `ALG`, `NKA` (an explicit NKA/NKDA assertion, SNOMED 716186003 / 409137002, and
  no active allergy) or `NR` (nothing recorded). **NR is never NKA.** The deployed PMR Swagger
  now documents S12 allergy history (`GET /pmr/patients/{rid}/allergies`), recording
  (`POST /pmr/patients/{rid}/allergies`) and status updates (`PATCH /pmr/allergies/{allergyRid}`);
  the frontend uses these operations.
- **v1.6 follow-up (27 Dec 2026):** These three are documented in
  [07-allergies](v1.6/pmr/07-allergies.md). A request records either an allergy or an NKA /
  NKDA statement (both or neither: 422); a statement while an allergy is active is 409
  `CONFLICT`; a new active allergy retracts the statement; `entered-in-error` is final.
- **Frontend progress:** The allergy view, recording, NKA/NKDA assertion and status-update
  workflows are implemented with permission and encounter-state checks. Their v1.6 operations
  have mocked test coverage; clinical writes have not been verified live.

<a id="gap-003"></a>
#### GAP-003 — Patient ID verification state

- **Resolved in:** `v1.4` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) has no ID verification field on
  `PatientResponse`.
- **What is needed:** Confirm if ID verification badge is in scope; if yes, add an explicit
  verification status field (for example verified / unverified) to `PatientResponse`.
- **Constraint:** Frontend keeps the verification badge hidden until an explicit field is provided.
- **Backend answer (23 Dec 2026):** Resolved in [v1.4](v1.4/pmr/03-banner.md): the banner returns
  `identityVerified` (and plate cards `variants.unidentified`). Nothing can set verification
  yet, so it is `false` for every patient until the "verify identity" action ships (PMR sprint
  3, with patient updates).
- **v1.6 follow-up (27 Dec 2026):** `POST /pmr/patients/{patientRid}/identity-verification`
  sets it (`method` = an HL7 v2 table 0203 identifier type the patient has) and `DELETE` clears
  it (200 with the new patient `version`): [09-patient-details-and-alerts](v1.6/pmr/09-patient-details-and-alerts.md).
- **Frontend follow-up:** The identity verification workflow and UI need business input from Alaa
  before implementation. The backend verification status and endpoints remain released.

<a id="gap-004"></a>
#### GAP-004 — Deceased status and non-VIP clinical alerts

- **Resolved in:** `v1.4` · **Type:** `New API` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) exposes `isVip`, but no deceased
  flag or clinical alert indicators.
- **What is needed:** Confirm which banner indicators are in scope (e.g., deceased status, isolation
  or clinical alerts) and expose explicit fields/endpoints for them.
- **Constraint:** Frontend will not infer these states from unrelated patient or encounter fields.
- **Backend answer (23 Dec 2026):** Resolved in [v1.4](v1.4/README.md). **Deceased:** EMR patients return
  `isDeceased` / `deceasedDatetime` (FHIR `Patient.deceased[x]`, set by a discharge with
  condition EXPIRED or disposition 20); the banner returns `deceased` and plate cards
  `variants.deceased`. **Alerts:** FHIR Flags, banner `alerts` (`code` `D I F V N` in that
  order, `label { en, ar }`, HL7 `category`, SNOMED `concept`) and plate `flags`. Creating
  flags comes later (manual flags with PMR sprint 3, the name-alert job with sprint 4), so the
  list is empty until then.
- **v1.6 follow-up (27 Dec 2026):** Manual alerts are live:
  `POST /pmr/patients/{patientRid}/flags` and `PATCH /pmr/flags/{flagRid}` for `V`, `I`, `F`, `D`
  (one active per letter; `N` is set only by the system, so a manual `N` is 422; `V` keeps the
  VIP mark in step). Banner `alerts[]` now carry `rid` and `version`. A discharge with
  disposition `expired` (PMR) or EXPIRED / 20 (EMR) marks the patient deceased:
  [09-patient-details-and-alerts](v1.6/pmr/09-patient-details-and-alerts.md), [10-actions](v1.6/pmr/10-actions.md).
- **Frontend follow-up:** The workflow and UI for adding and ending manual alerts need business
  input from Alaa before implementation. The backend alert endpoints remain released.

### v1.3 (hotfix)

| ID | Type | Module / Screen | Topic | Verified |
|---|---|---|---|---|
| [GAP-005](#gap-005) | Bug | Core / EMR (CORS) | CORS headers missing `X-Tenant-Id`, `X-Branch-Id`, `X-Trace-Id` | Verified live on Render (preflight `200`, `X-Trace-Id` exposed) |

<a id="gap-005"></a>
#### GAP-005 — CORS headers missing `X-Tenant-Id`, `X-Branch-Id`, and `X-Trace-Id`

- **Resolved in:** `v1.3 (hotfix)` · **Verified:** Live Render `OPTIONS` preflight returns `200` for
  `X-Tenant-Id`, `X-Branch-Id`, and `X-Trace-Id` with `Access-Control-Allow-Credentials: true`, and
  responses expose `X-Trace-Id`.
