# 09 – Role-based Security  (first try: Roles 100%)

## Access control = Authentication + Authorization
- **Authentication**: who is accessing (valid credentials).
- **Authorization**: can this user do this task (has required permissions).

## Users
- End-users managed in the **ODC Portal** (default ODC user provider): `https://<org>.outsystems.dev/useraccess/users`.
- Users are **invited by an administrator**; core info = email + password.

## Roles
- Authorization is granted **via Roles**; app-specific roles can be created.
- Each Role gets built-in actions: **Check<Role>Role(UserId)**, **Grant<Role>Role(UserId)**, **Revoke<Role>Role(UserId)**.
- Auto-created role with the app's name (e.g. `OSMDb`), can be renamed.

## Granting / revoking
- ODC Portal (UI), or programmatically in **Server Action** logic: `GrantRole` / `RevokeRole`.

## Checking permissions
- **Screens**: *Roles/Accessible by* property → Everyone, or Authenticated users with specified role(s) (user needs **one of** the roles). Unauthorized → login/permission screen.
- **Actions**: `Check<Role>Role(UserId)` in Client & Server actions → use in **If**.
- **Widgets**: If condition, Enabled / Visible property (use the **Client Action** check).
- **Always enforce on the server** (check role in Server Action too) – UI hiding alone isn't security.

## Flow
Register user in ODC Portal → Grant role → Check permissions.

## Exercise recap
OSMDbAdmin role; AddCastAndCrew screen restricted to it; links hidden with `If CheckOSMDbAdminRole()`; fields disabled for non-admins; server action raises exception if not admin.
