# Sunbird backend API — v1.6 (current)

Released **27 Dec 2026** (PMR sprint 3). Running on Render since then. 156 endpoints: everything
in [v1.5](../v1.5/README.md), plus 20 PMR endpoints (vitals, diagnoses and appointments tabs,
allergies, medications, patient details, ID verification, alerts, and the six action-bar writes)
and additive EMR changes. Nothing that already worked changes.

## Start here

1. Read the [integration guide](integration-guide.md), section 13 (PMR): the history tabs,
   allergies vs NKA / NKDA, medications, alerts, ID verification and the action bar.
2. Open the module file for the screen you are building (table below).
3. Try the calls with the Bruno collection in [`collection/`](collection/) (folder PMR) or in
   Swagger (`/swagger-ui.html`, group `pmr`).

| | Local | Render (shared test) |
|---|---|---|
| API | `http://localhost:8080/api/v1` | `https://sunbird-core-backend.onrender.com/api/v1` |
| Swagger | `http://localhost:8080/swagger-ui.html` | `https://sunbird-core-backend.onrender.com/swagger-ui.html` |

## What is new in v1.6

- **History tabs** ([06-history-tabs](pmr/06-history-tabs.md)): vitals with NEWS2 per time
  point (GAP-019), diagnoses (GAP-020) and appointments (GAP-021) across all encounters.
- **Allergies** ([07-allergies](pmr/07-allergies.md)): list, record an allergy or an NKA / NKDA
  statement, change status.
- **Medications** ([08-medications](pmr/08-medications.md)): list (GAP-022), record, change.
  Recording needs the new `MEDICATION_CREATE`: **sign in again** to receive it.
- **Patient details, ID verification and alerts**
  ([09-patient-details-and-alerts](pmr/09-patient-details-and-alerts.md)) (GAP-003).
- **Action bar** ([10-actions](pmr/10-actions.md)): order, vitals, diagnosis, appointment,
  transfer, discharge. Each follows the banner's `availableActions`.
- **Differs from the PMR OpenAPI v1.0 contract** (see the [CHANGELOG](../CHANGELOG.md)):
  vitals write returns `{ rids, point, flags, critical }`; orders need `name`; diagnoses need
  `display { en, ar }`; appointment `provider` is a practitioner's user id; transfer stays in
  the encounter's branch; discharge `other` needs `note`; `DELETE …/identity-verification`
  returns 200 with the new version.
- **EMR, additive:** `PUT /emr/patients/{rid}` accepts `nationalityIso2`;
  `POST /emr/adt/discharge` accepts `dischargeNote`.
- Gap status: [GAPS](../GAPS.md).

## All endpoints

### Core (admin)

| Module | Method | Path | What it does |
|---|---|---|---|
| [Authentication](core/01-auth.md) | `POST` | [`/api/v1/auth/register`](core/01-auth.md#post-auth-register) | Register (self sign-up) |
|  | `POST` | [`/api/v1/auth/login`](core/01-auth.md#post-auth-login) | Sign in |
|  | `POST` | [`/api/v1/auth/refresh`](core/01-auth.md#post-auth-refresh) | Refresh the session |
|  | `POST` | [`/api/v1/auth/logout`](core/01-auth.md#post-auth-logout) | Sign out |
|  | `GET` | [`/api/v1/auth/session`](core/01-auth.md#get-auth-session) | Current session profile |
|  | `PUT` | [`/api/v1/auth/change-password`](core/01-auth.md#put-auth-change-password) | Change own password |
| [Users](core/02-users.md) | `GET` | [`/api/v1/users`](core/02-users.md#get-users) | List users |
|  | `PATCH` | [`/api/v1/users/bulk-status`](core/02-users.md#patch-users-bulk-status) | Change the status of several users |
|  | `GET` | [`/api/v1/users/{id}`](core/02-users.md#get-users-id) | Get a user |
|  | `POST` | [`/api/v1/users`](core/02-users.md#post-users) | Create a user |
|  | `PUT` | [`/api/v1/users/{id}`](core/02-users.md#put-users-id) | Update a user |
|  | `PATCH` | [`/api/v1/users/{id}/status`](core/02-users.md#patch-users-id-status) | Change a user's status |
|  | `POST` | [`/api/v1/users/{id}/reset-password`](core/02-users.md#post-users-id-reset-password) | Reset a user's password |
|  | `DELETE` | [`/api/v1/users/{id}`](core/02-users.md#delete-users-id) | Delete a user |
|  | `GET` | [`/api/v1/users/{id}/sessions`](core/02-users.md#get-users-id-sessions) | A user's sessions |
|  | `DELETE` | [`/api/v1/users/{id}/sessions/all`](core/02-users.md#delete-users-id-sessions-all) | Sign a user out everywhere |
|  | `GET` | [`/api/v1/users/{id}/roles`](core/02-users.md#get-users-id-roles) | A user's roles |
|  | `POST` | [`/api/v1/users/{id}/roles/{roleId}`](core/02-users.md#post-users-id-roles-roleid) | Assign a role to a user |
|  | `DELETE` | [`/api/v1/users/{id}/roles/{roleId}`](core/02-users.md#delete-users-id-roles-roleid) | Remove a role from a user |
|  | `GET` | [`/api/v1/users/{id}/groups`](core/02-users.md#get-users-id-groups) | A user's groups |
|  | `GET` | [`/api/v1/users/{id}/effective-permissions`](core/02-users.md#get-users-id-effective-permissions) | A user's effective permissions |
| [Sessions](core/03-sessions.md) | `GET` | [`/api/v1/sessions/active`](core/03-sessions.md#get-sessions-active) | List active sessions |
|  | `DELETE` | [`/api/v1/sessions/{sessionId}`](core/03-sessions.md#delete-sessions-sessionid) | End a session |
| [Tenants](core/04-tenants.md) | `GET` | [`/api/v1/tenants`](core/04-tenants.md#get-tenants) | List tenants |
|  | `GET` | [`/api/v1/tenants/{id}`](core/04-tenants.md#get-tenants-id) | Get a tenant |
|  | `POST` | [`/api/v1/tenants`](core/04-tenants.md#post-tenants) | Create a tenant |
|  | `PUT` | [`/api/v1/tenants/{id}`](core/04-tenants.md#put-tenants-id) | Update a tenant |
|  | `PATCH` | [`/api/v1/tenants/{id}/status`](core/04-tenants.md#patch-tenants-id-status) | Change a tenant's status |
|  | `DELETE` | [`/api/v1/tenants/{id}`](core/04-tenants.md#delete-tenants-id) | Delete a tenant |
|  | `GET` | [`/api/v1/tenants/{id}/config`](core/04-tenants.md#get-tenants-id-config) | Tenant configuration |
|  | `PUT` | [`/api/v1/tenants/{id}/config/{key}`](core/04-tenants.md#put-tenants-id-config-key) | Set a tenant configuration value |
| [Branches](core/05-branches.md) | `GET` | [`/api/v1/branches`](core/05-branches.md#get-branches) | List branches |
|  | `GET` | [`/api/v1/branches/{id}`](core/05-branches.md#get-branches-id) | Get a branch |
|  | `POST` | [`/api/v1/branches`](core/05-branches.md#post-branches) | Create a branch |
|  | `PUT` | [`/api/v1/branches/{id}`](core/05-branches.md#put-branches-id) | Update a branch |
|  | `PATCH` | [`/api/v1/branches/{id}/status`](core/05-branches.md#patch-branches-id-status) | Change a branch's status |
|  | `DELETE` | [`/api/v1/branches/{id}`](core/05-branches.md#delete-branches-id) | Delete a branch |
| [Groups](core/06-groups.md) | `GET` | [`/api/v1/groups`](core/06-groups.md#get-groups) | List groups |
|  | `GET` | [`/api/v1/groups/{id}/members`](core/06-groups.md#get-groups-id-members) | Group members |
|  | `GET` | [`/api/v1/groups/{id}/roles`](core/06-groups.md#get-groups-id-roles) | Group roles |
|  | `GET` | [`/api/v1/groups/{id}`](core/06-groups.md#get-groups-id) | Get a group |
|  | `POST` | [`/api/v1/groups`](core/06-groups.md#post-groups) | Create a group |
|  | `PUT` | [`/api/v1/groups/{id}`](core/06-groups.md#put-groups-id) | Update a group |
|  | `DELETE` | [`/api/v1/groups/{id}`](core/06-groups.md#delete-groups-id) | Delete a group |
|  | `POST` | [`/api/v1/groups/{id}/members/{userId}`](core/06-groups.md#post-groups-id-members-userid) | Add a user to a group |
|  | `DELETE` | [`/api/v1/groups/{id}/members/{userId}`](core/06-groups.md#delete-groups-id-members-userid) | Remove a user from a group |
|  | `POST` | [`/api/v1/groups/{id}/roles/{roleId}`](core/06-groups.md#post-groups-id-roles-roleid) | Give a role to a group |
|  | `DELETE` | [`/api/v1/groups/{id}/roles/{roleId}`](core/06-groups.md#delete-groups-id-roles-roleid) | Remove a role from a group |
| [Roles](core/07-roles.md) | `GET` | [`/api/v1/roles`](core/07-roles.md#get-roles) | List roles |
|  | `GET` | [`/api/v1/roles/{id}/permissions`](core/07-roles.md#get-roles-id-permissions) | A role's permissions |
|  | `POST` | [`/api/v1/roles/{id}/permissions/batch`](core/07-roles.md#post-roles-id-permissions-batch) | Grant or revoke many permissions |
|  | `POST` | [`/api/v1/roles/{id}/permissions/{permId}`](core/07-roles.md#post-roles-id-permissions-permid) | Grant one permission |
|  | `DELETE` | [`/api/v1/roles/{id}/permissions/{permId}`](core/07-roles.md#delete-roles-id-permissions-permid) | Revoke one permission |
|  | `GET` | [`/api/v1/roles/{id}`](core/07-roles.md#get-roles-id) | Get a role |
|  | `POST` | [`/api/v1/roles`](core/07-roles.md#post-roles) | Create a role |
|  | `PUT` | [`/api/v1/roles/{id}`](core/07-roles.md#put-roles-id) | Update a role |
|  | `DELETE` | [`/api/v1/roles/{id}`](core/07-roles.md#delete-roles-id) | Delete a role |
| [Modules](core/08-modules.md) | `GET` | [`/api/v1/modules`](core/08-modules.md#get-modules) | List modules |
|  | `GET` | [`/api/v1/modules/{id}`](core/08-modules.md#get-modules-id) | Get a module |
|  | `POST` | [`/api/v1/modules`](core/08-modules.md#post-modules) | Create a module |
|  | `PUT` | [`/api/v1/modules/{id}`](core/08-modules.md#put-modules-id) | Update a module |
|  | `DELETE` | [`/api/v1/modules/{id}`](core/08-modules.md#delete-modules-id) | Delete a module |
| [Permissions](core/09-permissions.md) | `GET` | [`/api/v1/permissions`](core/09-permissions.md#get-permissions) | List permissions |
|  | `GET` | [`/api/v1/permissions/{id}`](core/09-permissions.md#get-permissions-id) | Get a permission |
|  | `POST` | [`/api/v1/permissions`](core/09-permissions.md#post-permissions) | Create a permission |
|  | `PUT` | [`/api/v1/permissions/{id}`](core/09-permissions.md#put-permissions-id) | Update a permission |
|  | `DELETE` | [`/api/v1/permissions/{id}`](core/09-permissions.md#delete-permissions-id) | Delete a permission |
| [Audit log](core/10-audit.md) | `GET` | [`/api/v1/audit/export`](core/10-audit.md#get-audit-export) | Export audit events as CSV |
|  | `GET` | [`/api/v1/audit`](core/10-audit.md#get-audit) | List audit events |
|  | `GET` | [`/api/v1/audit/{id}`](core/10-audit.md#get-audit-id) | Get one audit event |
| [Security](core/11-security.md) | `GET` | [`/api/v1/security/failed-login-summary`](core/11-security.md#get-security-failed-login-summary) | Failed sign-in summary |
| [Admin dashboard](core/12-dashboard.md) | `GET` | [`/api/v1/dashboard/stats`](core/12-dashboard.md#get-dashboard-stats) | Admin dashboard counters |

### EMR (screens)

| Module | Method | Path | What it does |
|---|---|---|---|
| [EMR — Patients](emr/01-patients.md) | `POST` | [`/api/v1/emr/patients`](emr/01-patients.md#post-emr-patients) | Register a patient |
|  | `GET` | [`/api/v1/emr/patients/mrn/{mrn}`](emr/01-patients.md#get-emr-patients-mrn-mrn) | Get a patient by MRN |
|  | `GET` | [`/api/v1/emr/patients/{rid}`](emr/01-patients.md#get-emr-patients-rid) | Get a patient by rid |
|  | `GET` | [`/api/v1/emr/patients/search`](emr/01-patients.md#get-emr-patients-search) | Search patients |
|  | `PUT` | [`/api/v1/emr/patients/{rid}`](emr/01-patients.md#put-emr-patients-rid) | Update patient demographics |
|  | `GET` | [`/api/v1/emr/patients/{rid}/log`](emr/01-patients.md#get-emr-patients-rid-log) | Patient change history |
| [EMR — Encounters](emr/02-encounters.md) | `POST` | [`/api/v1/emr/encounters`](emr/02-encounters.md#post-emr-encounters) | Create an encounter |
|  | `GET` | [`/api/v1/emr/patients/{rid}/encounters`](emr/02-encounters.md#get-emr-patients-rid-encounters) | List a patient's encounters |
|  | `PATCH` | [`/api/v1/emr/encounters/{rid}/status`](emr/02-encounters.md#patch-emr-encounters-rid-status) | Change encounter status |
| [EMR — Dashboard](emr/03-dashboard.md) | `GET` | [`/api/v1/emr/dashboard/summary`](emr/03-dashboard.md#get-emr-dashboard-summary) | Today's KPI summary |
|  | `POST` | [`/api/v1/emr/dashboard/refresh`](emr/03-dashboard.md#post-emr-dashboard-refresh) | Recompute today's KPI summary |
| [EMR — ADT (admit, register, pre-admit, transfer, discharge)](emr/04-adt.md) | `POST` | [`/api/v1/emr/adt/admit`](emr/04-adt.md#post-emr-adt-admit) | Admit an inpatient (A01) |
|  | `POST` | [`/api/v1/emr/adt/register`](emr/04-adt.md#post-emr-adt-register) | Register an outpatient or emergency visit (A04) |
|  | `POST` | [`/api/v1/emr/adt/preadmit`](emr/04-adt.md#post-emr-adt-preadmit) | Pre-admit a patient (A05) |
|  | `POST` | [`/api/v1/emr/adt/transfer`](emr/04-adt.md#post-emr-adt-transfer) | Transfer an admitted patient (A02) |
|  | `POST` | [`/api/v1/emr/adt/discharge`](emr/04-adt.md#post-emr-adt-discharge) | Discharge an admitted patient (A03) |
|  | `PATCH` | [`/api/v1/emr/adt/admit/{rid}/cancel`](emr/04-adt.md#patch-emr-adt-admit-rid-cancel) | Cancel an admission (A11) |
|  | `GET` | [`/api/v1/emr/patients/{rid}/admissions`](emr/04-adt.md#get-emr-patients-rid-admissions) | List a patient's admissions |
| [EMR — Vitals](emr/05-vitals.md) | `POST` | [`/api/v1/emr/vitals`](emr/05-vitals.md#post-emr-vitals) | Record a vital sign |
|  | `GET` | [`/api/v1/emr/vitals/encounter/{rid}`](emr/05-vitals.md#get-emr-vitals-encounter-rid) | List an encounter's vital signs |
| [EMR — Diagnoses](emr/06-diagnoses.md) | `POST` | [`/api/v1/emr/diagnoses`](emr/06-diagnoses.md#post-emr-diagnoses) | Add a diagnosis |
|  | `GET` | [`/api/v1/emr/encounters/{rid}/diagnoses`](emr/06-diagnoses.md#get-emr-encounters-rid-diagnoses) | List an encounter's diagnoses |
|  | `PATCH` | [`/api/v1/emr/diagnoses/{rid}/status`](emr/06-diagnoses.md#patch-emr-diagnoses-rid-status) | Change a diagnosis' status |
| [EMR — Orders (lab and radiology)](emr/07-orders.md) | `POST` | [`/api/v1/emr/orders`](emr/07-orders.md#post-emr-orders) | Place an order (NW) |
|  | `PATCH` | [`/api/v1/emr/orders/{rid}/cancel`](emr/07-orders.md#patch-emr-orders-rid-cancel) | Cancel an order (CA) |
|  | `GET` | [`/api/v1/emr/orders/encounter/{rid}`](emr/07-orders.md#get-emr-orders-encounter-rid) | List an encounter's orders |
| [EMR — Results and critical values](emr/08-results.md) | `POST` | [`/api/v1/emr/results`](emr/08-results.md#post-emr-results) | Record a result (ORU R01) |
|  | `GET` | [`/api/v1/emr/results/critical`](emr/08-results.md#get-emr-results-critical) | List critical results not yet acknowledged |
|  | `GET` | [`/api/v1/emr/results/{rid}`](emr/08-results.md#get-emr-results-rid) | Get a result with its observations |
|  | `POST` | [`/api/v1/emr/results/{rid}/acknowledge`](emr/08-results.md#post-emr-results-rid-acknowledge) | Acknowledge a critical result |
| [EMR — Appointments](emr/09-appointments.md) | `POST` | [`/api/v1/emr/appointments`](emr/09-appointments.md#post-emr-appointments) | Book an appointment (S12) |
|  | `PUT` | [`/api/v1/emr/appointments/{rid}`](emr/09-appointments.md#put-emr-appointments-rid) | Change an appointment (S13) |
|  | `PATCH` | [`/api/v1/emr/appointments/{rid}/cancel`](emr/09-appointments.md#patch-emr-appointments-rid-cancel) | Cancel an appointment (S14) |
|  | `GET` | [`/api/v1/emr/appointments/today`](emr/09-appointments.md#get-emr-appointments-today) | Today's appointments |

### PMR — Patient Medical Record (screens)

| Module | Method | Path | What it does |
|---|---|---|---|
| [PMR — Context](pmr/01-context.md) | `GET` | [`/api/v1/pmr/context`](pmr/01-context.md#get-pmr-context) | Context of the PMR screens |
| [PMR — Patient board](pmr/02-board.md) | `GET` | [`/api/v1/pmr/board`](pmr/02-board.md#get-pmr-board) | Plate cards for the patient board, with filter counts |
| [PMR — Folders, list and quick find](pmr/03-folders-list-search.md) | `GET` | [`/api/v1/pmr/folders`](pmr/03-folders-list-search.md#get-pmr-folders) | Folder pane with counts: My patients, wards, Pre-admissions, Closed 24h, New results |
|  | `GET` | [`/api/v1/pmr/list`](pmr/03-folders-list-search.md#get-pmr-list) | Grouped list rows of a folder |
|  | `GET` | [`/api/v1/pmr/search`](pmr/03-folders-list-search.md#get-pmr-search) | Quick find by MRN, name (en or ar) or national id |
| [PMR — Patient banner](pmr/04-banner.md) | `GET` | [`/api/v1/pmr/patients/{patientRid}/banner`](pmr/04-banner.md#get-pmr-patients-patientrid-banner) | Patient banner and available actions |
| [PMR — Record tabs (summary, visits, results, orders)](pmr/05-record-tabs.md) | `GET` | [`/api/v1/pmr/patients/{patientRid}/summary`](pmr/05-record-tabs.md#get-pmr-patients-patientrid-summary) | Summary tab: current encounter, visit history, safety, orders and results, vitals, NEWS2, active diagnoses |
|  | `GET` | [`/api/v1/pmr/patients/{patientRid}/visits`](pmr/05-record-tabs.md#get-pmr-patients-patientrid-visits) | Visits tab: the patient's encounters, newest first |
|  | `GET` | [`/api/v1/pmr/patients/{patientRid}/results`](pmr/05-record-tabs.md#get-pmr-patients-patientrid-results) | Results tab: lab and radiology result lines, critical and abnormal first |
|  | `POST` | [`/api/v1/pmr/patients/{patientRid}/results/seen`](pmr/05-record-tabs.md#post-pmr-patients-patientrid-results-seen) | Mark the patient's results as reviewed by the caller |
|  | `GET` | [`/api/v1/pmr/patients/{patientRid}/orders`](pmr/05-record-tabs.md#get-pmr-patients-patientrid-orders) | Orders tab: lab and radiology orders across encounters, newest first |
| [PMR — Vitals, diagnoses and appointments tabs](pmr/06-history-tabs.md) | `GET` | [`/api/v1/pmr/patients/{patientRid}/vitals`](pmr/06-history-tabs.md#get-pmr-patients-patientrid-vitals) | Vitals tab: latest values, trend series and NEWS2 across encounters |
|  | `GET` | [`/api/v1/pmr/patients/{patientRid}/diagnoses`](pmr/06-history-tabs.md#get-pmr-patients-patientrid-diagnoses) | Diagnoses tab: diagnosis history across encounters, newest first |
|  | `GET` | [`/api/v1/pmr/patients/{patientRid}/appointments`](pmr/06-history-tabs.md#get-pmr-patients-patientrid-appointments) | Appointments tab: the patient's upcoming or past appointments |
| [PMR — Allergies](pmr/07-allergies.md) | `GET` | [`/api/v1/pmr/patients/{patientRid}/allergies`](pmr/07-allergies.md#get-pmr-patients-patientrid-allergies) | Allergies tab: allergy list, status and the NKA / NKDA assertion |
|  | `POST` | [`/api/v1/pmr/patients/{patientRid}/allergies`](pmr/07-allergies.md#post-pmr-patients-patientrid-allergies) | Record an allergy, or assert no known allergies (NKA / NKDA) |
|  | `PATCH` | [`/api/v1/pmr/allergies/{allergyRid}`](pmr/07-allergies.md#patch-pmr-allergies-allergyrid) | Change an allergy's clinical or verification status |
| [PMR — Medications](pmr/08-medications.md) | `GET` | [`/api/v1/pmr/patients/{patientRid}/medications`](pmr/08-medications.md#get-pmr-patients-patientrid-medications) | Medications tab: the patient's medication statements |
|  | `POST` | [`/api/v1/pmr/patients/{patientRid}/medications`](pmr/08-medications.md#post-pmr-patients-patientrid-medications) | Record a medication statement |
|  | `PATCH` | [`/api/v1/pmr/medications/{medicationRid}`](pmr/08-medications.md#patch-pmr-medications-medicationrid) | Change a medication's status or end |
| [PMR — Patient details, ID verification and alerts](pmr/09-patient-details-and-alerts.md) | `POST` | [`/api/v1/pmr/patients/{patientRid}/flags`](pmr/09-patient-details-and-alerts.md#post-pmr-patients-patientrid-flags) | Raise a manual alert |
|  | `PATCH` | [`/api/v1/pmr/flags/{flagRid}`](pmr/09-patient-details-and-alerts.md#patch-pmr-flags-flagrid) | Change an alert's status |
|  | `PATCH` | [`/api/v1/pmr/patients/{patientRid}`](pmr/09-patient-details-and-alerts.md#patch-pmr-patients-patientrid) | Update details (demographics, contact, nationality) |
|  | `POST` | [`/api/v1/pmr/patients/{patientRid}/identity-verification`](pmr/09-patient-details-and-alerts.md#post-pmr-patients-patientrid-identity-verification) | Record that the patient's identity was verified |
|  | `DELETE` | [`/api/v1/pmr/patients/{patientRid}/identity-verification`](pmr/09-patient-details-and-alerts.md#delete-pmr-patients-patientrid-identity-verification) | Clear the identity verification |
| [PMR — Action-bar writes](pmr/10-actions.md) | `POST` | [`/api/v1/pmr/encounters/{encounterRid}/orders`](pmr/10-actions.md#post-pmr-encounters-encounterrid-orders) | New order (lab or radiology) |
|  | `POST` | [`/api/v1/pmr/encounters/{encounterRid}/vitals`](pmr/10-actions.md#post-pmr-encounters-encounterrid-vitals) | Record vitals |
|  | `POST` | [`/api/v1/pmr/encounters/{encounterRid}/diagnoses`](pmr/10-actions.md#post-pmr-encounters-encounterrid-diagnoses) | Add diagnosis (ICD-10) |
|  | `POST` | [`/api/v1/pmr/patients/{patientRid}/appointments`](pmr/10-actions.md#post-pmr-patients-patientrid-appointments) | Book appointment |
|  | `POST` | [`/api/v1/pmr/encounters/{encounterRid}/transfer`](pmr/10-actions.md#post-pmr-encounters-encounterrid-transfer) | Transfer to another ward or bed |
|  | `POST` | [`/api/v1/pmr/encounters/{encounterRid}/discharge`](pmr/10-actions.md#post-pmr-encounters-encounterrid-discharge) | Discharge; closes the encounter (becomes read-only) |
| [PMR — Practitioners](pmr/11-practitioners.md) | `GET` | [`/api/v1/pmr/practitioners`](pmr/11-practitioners.md#get-pmr-practitioners) | Practitioners of the tenant, for the attending pickers |
| [PMR — UI preferences](pmr/12-preferences.md) | `PUT` | [`/api/v1/pmr/me/preferences`](pmr/12-preferences.md#put-pmr-me-preferences) | Save UI preferences (last tab, density, group, sort, panel layout) |

### FHIR R4 (external systems only — screens do not call these)

| Module | Method | Path | What it does |
|---|---|---|---|
| [FHIR R4 (external systems only)](fhir/01-fhir-r4.md) | `GET` | [`/api/v1/fhir/Appointment/{id}`](fhir/01-fhir-r4.md#get-fhir-appointment-id) | Read a Appointment |
|  | `GET` | [`/api/v1/fhir/Appointment`](fhir/01-fhir-r4.md#get-fhir-appointment) | Search Appointments |
|  | `POST` | [`/api/v1/fhir/Bundle`](fhir/01-fhir-r4.md#post-fhir-bundle) | Submit a transaction Bundle |
|  | `GET` | [`/api/v1/fhir/metadata`](fhir/01-fhir-r4.md#get-fhir-metadata) | FHIR CapabilityStatement |
|  | `GET` | [`/api/v1/fhir/Condition/{id}`](fhir/01-fhir-r4.md#get-fhir-condition-id) | Read a Condition |
|  | `GET` | [`/api/v1/fhir/Condition`](fhir/01-fhir-r4.md#get-fhir-condition) | Search Conditions |
|  | `GET` | [`/api/v1/fhir/DiagnosticReport/{id}`](fhir/01-fhir-r4.md#get-fhir-diagnosticreport-id) | Read a DiagnosticReport |
|  | `GET` | [`/api/v1/fhir/DiagnosticReport`](fhir/01-fhir-r4.md#get-fhir-diagnosticreport) | Search DiagnosticReports |
|  | `GET` | [`/api/v1/fhir/Encounter/{id}`](fhir/01-fhir-r4.md#get-fhir-encounter-id) | Read an Encounter |
|  | `GET` | [`/api/v1/fhir/Encounter`](fhir/01-fhir-r4.md#get-fhir-encounter) | Search Encounters of a patient |
|  | `GET` | [`/api/v1/fhir/Observation/{id}`](fhir/01-fhir-r4.md#get-fhir-observation-id) | Read a Observation |
|  | `GET` | [`/api/v1/fhir/Observation`](fhir/01-fhir-r4.md#get-fhir-observation) | Search Observations |
|  | `GET` | [`/api/v1/fhir/Patient/{id}`](fhir/01-fhir-r4.md#get-fhir-patient-id) | Read a Patient |
|  | `GET` | [`/api/v1/fhir/Patient`](fhir/01-fhir-r4.md#get-fhir-patient) | Search Patients |
|  | `GET` | [`/api/v1/fhir/Patient/{id}/_history`](fhir/01-fhir-r4.md#get-fhir-patient-id-history) | Patient version history |
|  | `GET` | [`/api/v1/fhir/ServiceRequest/{id}`](fhir/01-fhir-r4.md#get-fhir-servicerequest-id) | Read a ServiceRequest |
|  | `GET` | [`/api/v1/fhir/ServiceRequest`](fhir/01-fhir-r4.md#get-fhir-servicerequest) | Search ServiceRequests |
