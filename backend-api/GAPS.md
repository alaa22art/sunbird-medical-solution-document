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
| [GAP-001](#gap-001) | Clarification | PMR / S05 | Branch plate code (`facilityCode` vs `branchPlateCode`) | Answered — planned for PMR sprint 0 |
| [GAP-002](#gap-002) | New API | PMR / S05 | Patient allergies and allergy status | Answered — planned (PMR) |
| [GAP-003](#gap-003) | New API | PMR / S05 | Patient ID verification state | Answered — planned for PMR sprint 1 |
| [GAP-004](#gap-004) | New API | PMR / S05 | Deceased status and non-VIP clinical alerts | Answered — planned for PMR sprint 0/1 |

<a id="gap-001"></a>
### GAP-001 — Branch plate code (`facilityCode` vs `branchPlateCode`)

- **Type:** `Clarification` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/02-encounters.md`](v1.3/emr/02-encounters.md) returns `facilityCode` on
  `EncounterResponse`.
- **What is needed:** Confirm whether `facilityCode` represents the branch plate code shown in the
  S05 banner, or expose a dedicated branch plate code field if they differ.
- **Constraint:** Frontend will not assume `facilityCode` equals `branchPlateCode` until confirmed.
- **Backend answer (22 Dec 2026):** They differ. `facilityCode` on an encounter is the facility code sent when it
  is opened; it defaults to the branch code (for example `MAIN`). The plate code is a separate
  3-letter code per branch (for example `OLY`). PMR sprint 0 adds an optional `plateCode` to
  branches (Core branch API, additive; existing branches get a default that admins can
  change), and the PMR banner and board return it as `classChip.branchPlateCode` /
  `branch.plateCode`. Keep not assuming `facilityCode` is the plate code.

<a id="gap-002"></a>
### GAP-002 — Patient allergies and allergy status

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** No allergy field on [`PatientResponse`](v1.3/emr/01-patients.md) and no EMR allergy
  endpoint.
- **What is needed:** Expose patient allergy items (substance, criticality/severity, reaction if
  applicable) and an explicit allergy status so the S05 banner can render allergy chips accurately.
- **Clinical safety constraint:** The API must distinguish between:
  1. Confirmed **No Known Allergies (NKA)**,
  2. **Not recorded / not yet assessed**, and
  3. **Known allergies** (list of items).
  Frontend must never infer NKA from an empty or missing list.
- **Backend answer (22 Dec 2026):** In PMR scope, following FHIR AllergyIntolerance. PMR sprint 0 adds the
  tables; the banner (PMR sprint 1) returns active allergies and `allergyStatus`, and the
  allergies tab endpoints follow in a later PMR sprint. Values: `clinicalStatus` (active |
  inactive | resolved), `verificationStatus` (unconfirmed | presumed | confirmed | refuted |
  entered-in-error), `category` (food | medication | environment | biologic), `criticality`
  (low | high | unable-to-assess), substance coded in SNOMED CT with `{ en, ar }` text.
  `allergyStatus`: `ALG_HIGH` / `ALG` (active allergies), `NKA` (an explicit assertion,
  SNOMED 716186003 or NKDA 409137002, and no active allergy), `NR` (nothing recorded).
  **NR is never returned as NKA**, as you asked.

<a id="gap-003"></a>
### GAP-003 — Patient ID verification state

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) has no ID verification field on
  `PatientResponse`.
- **What is needed:** Confirm if ID verification badge is in scope; if yes, add an explicit
  verification status field (for example verified / unverified) to `PatientResponse`.
- **Constraint:** Frontend keeps the verification badge hidden until an explicit field is provided.
- **Backend answer (22 Dec 2026):** In scope. PMR sprint 0 adds `identity_verified_at` / `identity_verified_by`
  (and `is_unidentified`) to patients; the PMR banner and plate cards return
  `identityVerified` (and `variants.unidentified`) from PMR sprint 1. Keep the badge hidden
  until then.

<a id="gap-004"></a>
### GAP-004 — Deceased status and non-VIP clinical alerts

- **Type:** `New API` · **Status:** `Answered` · **Found in:** `v1.3` · **Module / Screen:** PMR / S05 Record Banner
- **Current:** [`v1.3/emr/01-patients.md`](v1.3/emr/01-patients.md) exposes `isVip`, but no deceased
  flag or clinical alert indicators.
- **What is needed:** Confirm which banner indicators are in scope (e.g., deceased status, isolation
  or clinical alerts) and expose explicit fields/endpoints for them.
- **Constraint:** Frontend will not infer these states from unrelated patient or encounter fields.
- **Backend answer (22 Dec 2026):** **Deceased:** PMR sprint 0 adds `deceased_datetime` to patients (FHIR
  `Patient.deceased[x]`, set by a discharge with a deceased outcome) and the EMR patient
  responses gain `isDeceased` and `deceasedDatetime` (additive, will be in the next docs
  version). The PMR banner returns `deceased`. **Alerts:** FHIR Flag — VIP, isolation, fall
  risk, DNR and name alert (letters `V I F D N`, ordered D, I, F, V, N) come back as the
  banner's `alerts` and the plate's `flags` from PMR sprint 1. Do not infer them from other
  fields.


---

## Resolved

When backend ships a fix or new release, move resolved items here grouped by the version they
shipped in (for example `v1.3 (hotfix)` or `v1.4`) with links to the released docs.

### v1.3 (hotfix, 22 Dec 2026)

| ID | Type | Module / Screen | Topic | Status |
|---|---|---|---|---|
| [GAP-005](#gap-005) | Bug | Core / EMR (CORS) | CORS headers missing `X-Tenant-Id`, `X-Branch-Id`, `X-Trace-Id` | Resolved |

<a id="gap-005"></a>
### GAP-005 — CORS headers missing `X-Tenant-Id`, `X-Branch-Id`, and `X-Trace-Id`

- **Type:** `Bug` · **Status:** `Resolved` · **Found in:** `v1.3` · **Module / Screen:** Core / EMR (all cross-origin browser requests)
- **Current:** [`v1.3/integration-guide.md`](v1.3/integration-guide.md) already requires platform
  admins to send `X-Tenant-Id` on EMR calls, supports `X-Branch-Id` for branch scoping, and allows
  sending/reading `X-Trace-Id`. However, `CorsConfig` (`com.sunbird.core.config.CorsConfig`) only
  allows `Accept`, `Authorization`, `Content-Type`, `Origin`, `X-Requested-With` in
  `allowedHeaders`, and only `Set-Cookie`, `Content-Disposition` in `exposedHeaders`. Browser
  preflight (`OPTIONS`) requests carrying `X-Tenant-Id` (or `X-Branch-Id` / `X-Trace-Id`) fail with
  a CORS rejection, and browser JS cannot read the `X-Trace-Id` response header.
- **What is needed:**
  1. Add `X-Tenant-Id`, `X-Branch-Id`, and `X-Trace-Id` to `configuration.setAllowedHeaders(...)`
     (keeping explicit header names, not `"*"`, because `allowCredentials` is `true`).
  2. Add `X-Trace-Id` to `configuration.setExposedHeaders(...)` so frontend error handling can read
     `response.headers['x-trace-id']` as documented in [`v1.3/integration-guide.md`](v1.3/integration-guide.md).
- **Constraint:** Keep `allowCredentials = true` and explicit `allowedOrigins` / `allowedHeaders` so
  browser cookie authentication continues to work across origins.
- **Backend answer (22 Dec 2026):** Fixed in backend PR #75 (merged 22 Dec; Render deploys
  `main` automatically). `X-Branch-Id`, `X-Tenant-Id` and `X-Trace-Id` are allowed request headers;
  `X-Trace-Id` and `Location` are exposed. `allowCredentials` and the explicit origin list are
  unchanged. No frontend change and no contract change: the server now matches what
  [`v1.3/integration-guide.md`](v1.3/integration-guide.md) already says.


