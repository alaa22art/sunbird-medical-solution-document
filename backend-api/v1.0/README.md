# Sunbird backend API — v1.0 (Core admin)

Released **26 Oct 2026**, when the frontend switched from the NestJS backend to the Spring Boot
backend. 72 endpoints for the admin console.

> **Superseded by [v1.1](../v1.1/README.md)**, which keeps all of these endpoints unchanged. Read
> v1.1 for new work; this folder stays as the record of what v1.0 contained.

Start with the [integration guide](integration-guide.md), then the module files below.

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
