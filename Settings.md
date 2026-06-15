# Settings

## System

The **System** section in Settings contains app-wide configuration options that affect how Dosh calculates and displays budget data.

### Week Start Day

Dosh uses a weekly budget period. By default, weeks run **Sunday–Saturday**. You can change this to **Monday–Sunday** here.

This affects:
- Which day the Budget page considers the start of a week
- Which weekly transactions are included in a category's "Spent" total
- Week navigation arrows on the Budget page

> Changing the week start day takes effect immediately. Historical budget views will reflect the new week boundaries retroactively.

### Date Format

Choose how dates are displayed throughout the UI. This affects Ledger, Budget, Reports, Audit, Settings, and CSV import preview dates.

Available formats:

- `DD/MM/YY`
- `DD/MM/YYYY`
- `MM/DD/YY`
- `MM/DD/YYYY`
- `YY/MM/DD`
- `YYYY/MM/DD`
- `YY/DD/MM`
- `YYYY/DD/MM`

For month-only labels, Dosh removes the day while keeping the selected order. For example, `DD/MM/YYYY` becomes `MM/YYYY`, while `YYYY/DD/MM` becomes `YYYY/MM`.

### Dynamic Calculations

When enabled, budget calculations (such as weekly equivalents and catch-up) update dynamically based on the current date rather than the start of the week. This keeps planning figures accurate throughout the week rather than only recalculating at week boundaries.

## User Management

All admin users can see the user list. Creating and managing additional users is done from the Settings page.

### Adding a User

Click **New User**, enter a username and password, and pick a role. The new user can log in immediately.

### Roles

Dosh supports two roles:

- **Admin** — full access to all features. The first user created during setup is always an admin.
- **Read-only** — can log in and view only the Budget, Ledger, and Reports pages. Read-only users cannot create, edit, delete, or import anything anywhere in the app, and have no access to Rules, Settings, Users, the Audit log, receipts, or CSV import. This is useful for sharing your finances with an accountant, a partner, or an AI assistant without granting edit access.

Admins can promote a read-only user to admin, or demote an admin to read-only, from the Settings → Users list. Demoting a user immediately invalidates their active sessions, forcing them to re-authenticate with reduced access. Dosh prevents demoting or deleting the last remaining admin.

### Passwords

Passwords can be changed from the Settings page by any user.

If a user is **locked out** and cannot log in, use the CLI reset script to reset their password directly against the database:

**Development:**
```bash
cd backend && npm run reset-password -- <username> <newpassword>
```

**Docker (production):**
```bash
docker exec -it dosh node /app/backend/dist/scripts/resetPassword.js <username> <newpassword>
```

The script invalidates all existing sessions for the user, forcing a fresh login.

## Read-only API

The **Read-only API** section (visible to admins only) lets you generate a static Bearer token for read-only external access to your budget data. The token can be used by any external tool or script that needs to read your budget without logging in.

### Generating a Token

Click **Generate Token**. A 64-character hex token is created locally and saved immediately. It is shown masked by default — click **Reveal** to see the full value, and **Copy** to copy it to your clipboard.

Click **Regenerate Token** at any time to invalidate the old token and issue a new one.

### Using the Token

Pass the token as a `Bearer` header on requests to the read-only endpoints:

```
Authorization: Bearer <your-token>
```

See [API Reference → Read-only API](API-Reference#read-only-api) for the available endpoints and response shapes.

> The token grants read-only access to accounts, budget data, and transactions only. It cannot be used to create, edit, or delete anything, and provides no access to users, settings, rules, or reports.

## Audit Log

All actions in Dosh are recorded in an audit log. To view the audit trail, go to **Audit** in the sidebar. The log shows:

- Date and time
- Username
- Event type (e.g. transaction created, budget updated, user login)
- Entity affected (account name, category name, etc.)
- **Client IP address** — the IP of the device that performed the action

The audit log is read-only and visible to all users.

### Failed Login Attempts

Failed login attempts are recorded in the audit trail. Each failed attempt logs the username that was used and the client IP address, making it possible to detect brute-force or unauthorised access attempts.
