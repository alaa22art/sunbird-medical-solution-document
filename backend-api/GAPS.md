# Backend API — Open Gaps

> **Not deployed.** Items here are frontend-reported bugs, clarifications, and missing API
> capabilities found against a released version (current: [`v1.3`](v1.3/README.md)). Do not treat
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

## Open — against v1.3

| ID | Type | Module / Screen | Topic | Status |
|---|---|---|---|---|
| [GAP-001](#gap-001) | Clarification | PMR / S05 | Branch plate code (`facilityCode` vs `branchPlateCode`) | Open |
| [GAP-002](#gap-002) | New API | PMR / S05 | Patient allergies and allergy status | Open |
| [GAP-003](#gap-003) | New API | PMR / S05 | Patient ID verification state | Open |
| [GAP-004](#gap-004) | New API | PMR / S05 | Deceased status and non-VIP clinical alerts | Open |
| [GAP-006](#gap-006) | New API | PMR / S05 | List results by patient or encounter | Open |
| [GAP-007](#gap-007) | New API | PMR / S05 | Filter critical results by patient | Open |
| [GAP-008](#gap-008) | New API | PMR / S05 | NEWS2 early warning score and band | Open |
| [GAP-009](#gap-009) | New API | PMR / S05 | Readmission (30 days) and ED return (72 h) flags | Open |
| [GAP-010](#gap-010) | New API | PMR / S05 | Active diagnoses across all of a patient's visits | Open |
| [GAP-011](#gap-011) | Clarification | PMR / S05 | Display name for attending provider IDs | Open |
| [GAP-012](#gap-012) | Clarification | PMR / S05 | How a day case (DC) is identified | Open |
| [GAP-013](#gap-013) | Clarification | PMR / S05 | Permission that controls nationality visibility | Open |
| [GAP-014](#gap-014) | New API | PMR / S18 | Late entry documentation on closed encounters | Open |
| [GAP-015](#gap-015) | New API | PMR / S15 | Lab and radiology order catalogue lookup | Open |
| [GAP-016](#gap-016) | New API | PMR / S16 | Ward/room/bed location catalogue and cross-branch transfer | Open |
| [GAP-017](#gap-017) | Clarification | PMR / S05, S19 | Critical result acknowledgement `actionTaken` note | Open |
| [GAP-018](#gap-018) | New API | PMR / S08 Orders | Patient-level orders across encounters | Open |
| [GAP-019](#gap-019) | New API | PMR / S09 Vitals | Patient-level vitals and date-range filtering | Open |
| [GAP-020](#gap-020) | New API | PMR / S10 Diagnoses | Diagnosis history across encounters | Open |
| [GAP-021](#gap-021) | New API | PMR / S11 Appointments | Patient appointment history and server-side filtering | Open |
| [GAP-022](#gap-022) | New API | PMR / S12 Allergies & Medications | Patient medication list | Open |
| [GAP-023](#gap-023) | New API | PMR / S13 Coverage | Patient coverage and pre-authorisations | Open |
| [GAP-024](#gap-024) | New API | PMR / S14 Audit | Patient-scoped clinical audit history | Open |

<a id="gap-001"></a>
### GAP-001 — Branch plate code (`facilityCode` vs `branchPlateCode`)

- **Type:** `Clarification` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) returns `facilityCode` on
  `EncounterResponse`.
- **What is needed:** Confirm whether `facilityCode` represents the branch plate code shown in the
  S05 banner, or expose a dedicated branch plate code field if they differ.
- **Note:** The same doc says `facilityCode` defaults to the branch code when an encounter is created.
  The open question is whether that code is the short plate code in the blueprint (for example `OLY`).
- **Constraint:** Frontend will not assume `facilityCode` equals `branchPlateCode` until confirmed.

<a id="gap-002"></a>
### GAP-002 — Patient allergies and allergy status

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** No allergy field on [`PatientResponse`](v1.3/emr/01-patients.md) and no EMR allergy
  endpoint.
- **What is needed:** Expose patient allergy items (substance, criticality/severity, reaction if
  applicable) and an explicit allergy status so the S05 banner can render allergy chips accurately.
- **Clinical safety constraint:** The API must distinguish between:
  1. Confirmed **No Known Allergies (NKA)**,
  2. **Not recorded / not yet assessed**, and
  3. **Known allergies** (list of items).
  Frontend must never infer NKA from an empty or missing list.

<a id="gap-003"></a>
### GAP-003 — Patient ID verification state

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) has no ID verification field on
  `PatientResponse`.
- **What is needed:** Confirm if ID verification badge is in scope; if yes, add an explicit
  verification status field (for example verified / unverified) to `PatientResponse`.
- **Constraint:** Frontend keeps the verification badge hidden until an explicit field is provided.

<a id="gap-004"></a>
### GAP-004 — Deceased status and non-VIP clinical alerts

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) exposes `isVip`, but no deceased
  flag or clinical alert indicators.
- **What is needed:** Confirm which banner indicators are in scope (e.g., deceased status, isolation
  or clinical alerts) and expose explicit fields/endpoints for them.
- **Constraint:** Frontend will not infer these states from unrelated patient or encounter fields.

<a id="gap-006"></a>
### GAP-006 — List results by patient or encounter

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Orders and results card
- **Current:** [`v1.3/emr/08-results.md`](v1.3/emr/08-results.md) can read one result by `rid` and list
  unacknowledged critical results. It cannot list a patient's or an encounter's results, and orders
  do not return the `rid` of their result.
- **What is needed:** A paged list of results with their observations for a patient or an encounter,
  newest first, and a way to get the count of new abnormal results shown on the card.
- **Constraint:** Return only the types the caller may read (`LABORATORY_READ`, `RADIOLOGY_READ`), as
  the existing lists do. Until then the card shows "Recent results: Not available yet".

<a id="gap-007"></a>
### GAP-007 — Filter critical results by patient

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Safety and alerts card
- **Current:** `GET /emr/results/critical` in [`v1.3/emr/08-results.md`](v1.3/emr/08-results.md) accepts
  only `page` and `size`, and returns unacknowledged critical results for the whole tenant.
- **What is needed:** A patient filter (for example `patientRid`) on this endpoint, or an equivalent
  patient-level list.
- **Privacy and safety constraint:** To show one patient's critical results, the browser must download
  other patients' results every 60 seconds and discard them. It reads at most 500 rows, so on a longer
  list the page can only say that not all critical results could be checked.

<a id="gap-008"></a>
### GAP-008 — NEWS2 early warning score and band

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Latest vitals card
- **Current:** [`v1.3/emr/05-vitals.md`](v1.3/emr/05-vitals.md) returns individual vital signs with flags,
  but no early warning score.
- **What is needed:** The NEWS2 score, its band (low, medium, high) and the time it applies to, with an
  explicit state for when there are not enough readings to calculate it.
- **Clinical safety constraint:** The PMR blueprint assigns this calculation to the backend. Frontend
  will not calculate or estimate it, and shows "NEWS2: Not available yet".

<a id="gap-009"></a>
### GAP-009 — Readmission (30 days) and ED return (72 h) flags

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Visit history card
- **Current:** [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) lists a patient's encounters without
  these flags. The PMR blueprint names them `readmission30d` and `edReturn72h`.
- **What is needed:** Both flags for the patient's current visit, with the rule used to set each one.
- **Constraint:** Frontend will not derive these from visit dates. The tags stay hidden until supplied.

<a id="gap-010"></a>
### GAP-010 — Active diagnoses across all of a patient's visits

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Summary, Active diagnoses card
- **Current:** [`v1.3/emr/06-diagnoses.md`](v1.3/emr/06-diagnoses.md) lists diagnoses for one encounter only.
- **What is needed:** A patient-level list of diagnoses that can be filtered to active ones, including
  the encounter each one was recorded in.
- **Clinical safety constraint:** A long-term condition recorded at an earlier visit does not appear
  today, so the card is labelled "this encounter" and must not be read as the full problem list.

<a id="gap-011"></a>
### GAP-011 — Display name for attending provider IDs

- **Type:** `Clarification` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner and Current encounter card
- **Current:** `attendingProvider` ([encounters](v1.3/emr/02-encounters.md)) and `attendingProviderId`
  ([admissions](v1.3/emr/04-adt.md)) hold an ID such as `DR001`. The design shows a name ("Dr. Khalid").
- **What is needed:** Confirm how to get the provider's name from the ID. If there is no way today, add
  the display name (English and Arabic) to both responses.
- **Constraint:** Frontend shows the ID as received until then.

<a id="gap-012"></a>
### GAP-012 — How a day case (DC) is identified

- **Type:** `Clarification` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner and Visit history card
- **Current:** `patientClass` in [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) has no day-case
  value. The PMR blueprint shows DC as its own class, taken from HL7 PV1-18 (Patient Type).
- **What is needed:** Confirm which field and value mark a day case (for example `encounterType`), or
  add one.
- **Constraint:** Until confirmed, the DC count is hidden and a day case is counted under whatever
  `patientClass` it was given.

<a id="gap-013"></a>
### GAP-013 — Permission that controls nationality visibility

- **Type:** `Clarification` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) returns `nationality` to every caller with
  `PATIENT_MGMT_READ`. The PMR blueprint limits it to users with `PMR:VIEW_NATIONALITY` (Registration
  and Admin), which is not a v1.3 permission. The role list is still an open decision (O6).
- **What is needed:** Confirm who may see nationality, and the permission code that controls it.
- **Privacy constraint:** The backend should omit the value for callers without that permission, because
  hiding it only in the UI still sends it to the browser. Today everyone who can open the record sees it.

<a id="gap-014"></a>
### GAP-014 — Late entry documentation on closed encounters

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S18 Late Entry Dialog & Action Bar
- **Current:** Clinical writes on a `FINISHED` or `CANCELLED` encounter return `409 ENCOUNTER_CLOSED`
  with no late-entry endpoint or `ENCOUNTER:LATE_ENTRY` permission in `v1.3`.
- **What is needed:** An endpoint (Blueprint §6.4: `POST /encounters/{id}/late-entries`) accepting
  `action` (`NEW_ORDER`, `RECORD_VITALS`, `ADD_DIAGNOSIS`, `RECORD_ALLERGY`), a mandatory `reason`
  (≥ 10 characters, else `422 LATE_ENTRY_REASON_REQUIRED`), and the action payload, guarded by an
  explicit late-entry permission.
- **Constraint:** Until available, the action bar renders the "Late entry (reason required)" button
  disabled on closed encounters.

<a id="gap-015"></a>
### GAP-015 — Lab and radiology order catalogue lookup

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S15 New Order Dialog
- **Current:** `POST /emr/orders` in [`v1.3/emr/07-orders.md`](v1.3/emr/07-orders.md) requires
  `serviceCode` (LOINC) and `serviceName`, but `v1.3` has no order catalogue search endpoint.
- **What is needed:** A search/list endpoint for the tenant's orderable lab tests and radiology
  studies returning display name, `serviceCode`, default specimen/body site, and category.
- **Constraint:** Until available, the New Order dialog requires manual entry of `serviceName` and
  `serviceCode`.

<a id="gap-016"></a>
### GAP-016 — Ward/room/bed location catalogue and cross-branch transfer

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S16 Transfer Dialog
- **Current:** `POST /emr/adt/transfer` in [`v1.3/emr/04-adt.md`](v1.3/emr/04-adt.md) accepts
  free-text `toWard`, `toRoom`, `toBed` strings and has no `toBranchId` field or ward/bed lookup
  endpoint.
- **What is needed:** A location/ward/bed lookup endpoint per branch, and confirmation (or field
  addition) for transferring a patient across branches (`toBranchId`).
- **Constraint:** Until available, the Transfer dialog uses free-text ward, room, and bed inputs
  within the current branch.

<a id="gap-017"></a>
### GAP-017 — Critical result acknowledgement `actionTaken` note

- **Type:** `Clarification` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Safety Card & S19 Acknowledge Dialog
- **Current:** `POST /emr/results/{rid}/acknowledge` in [`v1.3/emr/08-results.md`](v1.3/emr/08-results.md)
  takes no request body and stores only `acknowledgedAt` and `acknowledgedBy`. Blueprint §6.5 (S19)
  also records `actionTaken` for JCI traceability.
- **What is needed:** Confirm whether `actionTaken` will be added to the acknowledge request and
  response, or whether body-less acknowledgement is the intended contract.
- **Constraint:** Frontend will match the confirmed contract before adding the `actionTaken` field.

<a id="gap-018"></a>
### GAP-018 — Patient-level orders across encounters

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S08 Orders
- **Current:** [`v1.3/emr/07-orders.md`](v1.3/emr/07-orders.md) lists orders for one encounter at a time.
  The PMR Orders tab is a patient-level history; the frontend currently requires selecting each
  encounter to see its orders.
- **What is needed:** A paged patient-level orders endpoint covering all encounters, with the
  encounter reference on each order and server-side status/date filters. Preserve the existing
  per-order-type permission filtering.
- **Constraint:** The UI will not imply that one encounter's order list is the patient's complete
  order history.

<a id="gap-019"></a>
### GAP-019 — Patient-level vitals and date-range filtering

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S09 Vitals
- **Current:** [`v1.3/emr/05-vitals.md`](v1.3/emr/05-vitals.md) lists readings for one encounter and
  accepts no date-range filters. The PMR Vitals tab shows patient trends; the frontend currently
  selects an encounter and filters the readings returned for that encounter.
- **What is needed:** A paged patient-level vitals endpoint with encounter references and `from` /
  `to` filters so trend ranges can cover the patient's history without loading unrelated readings.
- **Constraint:** The frontend will not present a selected encounter's trend as a patient-wide trend.

<a id="gap-020"></a>
### GAP-020 — Diagnosis history across encounters

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S10 Diagnoses
- **Current:** [`v1.3/emr/06-diagnoses.md`](v1.3/emr/06-diagnoses.md) lists diagnoses for one encounter.
  Existing [GAP-010](#gap-010) requests active diagnoses for the S05 summary; it does not provide
  the S10 history of active and resolved diagnoses across visits. The frontend currently requires
  selecting each encounter.
- **What is needed:** A paged patient-level diagnosis history, including each diagnosis' encounter
  and status, with a status filter.
- **Constraint:** The S10 history will not be represented as complete based on a single encounter.

<a id="gap-021"></a>
### GAP-021 — Patient appointment history and server-side filtering

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S11 Appointments
- **Current:** [`v1.3/emr/09-appointments.md`](v1.3/emr/09-appointments.md) only lists today's UTC
  appointments and has no patient filter. The frontend must download the tenant's schedule and
  filter it by patient, and cannot show the patient's past or future appointments.
- **What is needed:** A paged patient-level appointment list with upcoming/past, date-range, and
  status filters, restricted to the requested patient by the server.
- **Privacy constraint:** Do not require the browser to retrieve other patients' appointment data
  in order to render one patient's record.

<a id="gap-022"></a>
### GAP-022 — Patient medication list

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S12 Allergies & Medications
- **Current:** The v1.3 EMR API has no patient medication-list endpoint. The PMR blueprint calls for
  current medications, but the frontend cannot verify whether any are active.
- **What is needed:** A permission-protected, patient-level medication list with medication name,
  dose, route, frequency, status, and relevant start/stop dates.
- **Clinical safety constraint:** The frontend will not equate missing medication data with no active
  medications.

<a id="gap-023"></a>
### GAP-023 — Patient coverage and pre-authorisations

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S13 Coverage
- **Current:** The v1.3 EMR API has no patient coverage endpoint. The PMR blueprint calls for payer,
  policy, eligibility, and pre-authorisation information.
- **What is needed:** A permission-protected patient coverage endpoint exposing policy/payer details,
  coverage validity, eligibility state and timestamp/source, and pre-authorisations with their
  statuses.
- **Constraint:** The frontend will show coverage as unavailable until the API returns it; it will
  not infer eligibility or coverage from other patient fields.

<a id="gap-024"></a>
### GAP-024 — Patient-scoped clinical audit history

- **Type:** `New API` · **Status:** `Open` · **Found in:** `v1.3` · **Module / Screen:** PMR / S14 Audit
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) exposes a patient change log for
  profile changes only. The general [`v1.3/core/10-audit.md`](v1.3/core/10-audit.md) list is not
  patient-scoped and does not provide a patient-specific clinical record history. The PMR Audit tab
  calls for who viewed or changed the record and when.
- **What is needed:** A permission-protected, paged patient-scoped audit history for relevant record
  views and clinical changes, including actor, event, timestamp, and affected record. Define whether
  a patient-scoped export is supported.
- **Privacy constraint:** Do not retrieve the tenant-wide audit list and filter it in the browser to
  build an individual patient's history.

---

## Resolved

### v1.3 (hotfix)

| ID | Type | Module / Screen | Topic | Verified |
|---|---|---|---|---|
| [GAP-005](#gap-005) | Bug | Core / EMR (CORS) | CORS headers missing `X-Tenant-Id`, `X-Branch-Id`, `X-Trace-Id` | Verified live on Render (preflight `200`, `X-Trace-Id` exposed) |

<a id="gap-005"></a>
#### GAP-005 — CORS headers missing `X-Tenant-Id`, `X-Branch-Id`, and `X-Trace-Id`

- **Resolved in:** `v1.3 (hotfix)` · **Verified:** Live Render `OPTIONS` preflight returns `200` for
  `X-Tenant-Id`, `X-Branch-Id`, and `X-Trace-Id` with `Access-Control-Allow-Credentials: true`, and
  responses expose `X-Trace-Id`.
