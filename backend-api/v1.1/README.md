# Sunbird backend API — v1.1

> **Superseded by [v1.2](../v1.2/README.md)** (13 Dec 2026). Read v1.2 for new work; this folder
> stays as the record of what v1.1 contained.

Released **9 Dec 2026** (EMR sprint 1). 89 endpoints: the
72 Core admin endpoints from [v1.0](../v1.0/README.md), unchanged, plus 10 EMR endpoints for
the screens and 7 FHIR endpoints for external systems.

## Start here

1. Read the [integration guide](integration-guide.md): cookies and refresh, the two response
   formats (Core vs EMR), error codes and what the UI should do, tenant and branch headers,
   paging, dates, bilingual names, `version` for edits, permissions.
2. Open the module file for the screen you are building (table below). Each endpoint has its
   permission, path and query parameters, request and response fields, an example, and its errors.
3. Try the calls with the Bruno collection in [`collection/`](collection/) or in Swagger
   (`/swagger-ui.html` on the server).

| | Local | Render (shared test) |
|---|---|---|
| API | `http://localhost:8080/api/v1` | `https://sunbird-core-backend.onrender.com/api/v1` |
| Swagger | `http://localhost:8080/swagger-ui.html` | `https://sunbird-core-backend.onrender.com/swagger-ui.html` |

## What is new in v1.1

- EMR patients, encounters and dashboard (`/api/v1/emr/...`), in the EMR envelope
  `{ success, code, message, data, timestamp, traceId }`.
- FHIR R4 read API (`/api/v1/fhir/...`) for external systems.
- New permission codes `ENCOUNTER_MGMT_CREATE/READ/UPDATE`, `EMR_DASHBOARD_READ/REFRESH`; users
  must sign in again to receive them.
- Swagger split into groups `core`, `emr`, `fhir`.
- No Core endpoint changed. Full list: [CHANGELOG](../CHANGELOG.md).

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
|  | `GET` | [`/api/v1/emr/patients/search`](emr/01-patients.md#get-emr-patients-search) | Search patients |
|  | `PUT` | [`/api/v1/emr/patients/{rid}`](emr/01-patients.md#put-emr-patients-rid) | Update patient demographics |
|  | `GET` | [`/api/v1/emr/patients/{rid}/log`](emr/01-patients.md#get-emr-patients-rid-log) | Patient change history |
| [EMR — Encounters](emr/02-encounters.md) | `POST` | [`/api/v1/emr/encounters`](emr/02-encounters.md#post-emr-encounters) | Create an encounter |
|  | `GET` | [`/api/v1/emr/patients/{rid}/encounters`](emr/02-encounters.md#get-emr-patients-rid-encounters) | List a patient's encounters |
|  | `PATCH` | [`/api/v1/emr/encounters/{rid}/status`](emr/02-encounters.md#patch-emr-encounters-rid-status) | Change encounter status |
| [EMR — Dashboard](emr/03-dashboard.md) | `GET` | [`/api/v1/emr/dashboard/summary`](emr/03-dashboard.md#get-emr-dashboard-summary) | Today's KPI summary |
|  | `POST` | [`/api/v1/emr/dashboard/refresh`](emr/03-dashboard.md#post-emr-dashboard-refresh) | Recompute today's KPI summary |

### FHIR R4 (external systems only — screens do not call these)

| Module | Method | Path | What it does |
|---|---|---|---|
| [FHIR R4 (external systems only)](fhir/01-fhir-r4.md) | `POST` | [`/api/v1/fhir/Bundle`](fhir/01-fhir-r4.md#post-fhir-bundle) | Submit a Bundle (scaffold) |
|  | `GET` | [`/api/v1/fhir/metadata`](fhir/01-fhir-r4.md#get-fhir-metadata) | FHIR CapabilityStatement |
|  | `GET` | [`/api/v1/fhir/Encounter/{id}`](fhir/01-fhir-r4.md#get-fhir-encounter-id) | Read an Encounter |
|  | `GET` | [`/api/v1/fhir/Encounter`](fhir/01-fhir-r4.md#get-fhir-encounter) | Search Encounters of a patient |
|  | `GET` | [`/api/v1/fhir/Patient/{id}`](fhir/01-fhir-r4.md#get-fhir-patient-id) | Read a Patient |
|  | `GET` | [`/api/v1/fhir/Patient`](fhir/01-fhir-r4.md#get-fhir-patient) | Search Patients |
|  | `GET` | [`/api/v1/fhir/Patient/{id}/_history`](fhir/01-fhir-r4.md#get-fhir-patient-id-history) | Patient version history |
