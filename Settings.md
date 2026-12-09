# Settings

Settings is available to admins only (read-only users don't see it). It has five sections: **General**, **Users**, **Audit Log**, **Read-only API** and **System**.

## General

These options affect how Dosh calculates and displays budget data for everyone.

### First Day of Week

Dosh uses a weekly budget period. By default, weeks run **Sunday–Saturday**. You can change this to **Monday–Sunday** here.

This affects:
- Which day the Budget page considers the start of a week
- Which weekly transactions are included in a category's "Spent" total
- Week navigation arrows on the Budget page
- Fortnightly and annual period boundaries (annual categories reset in Week 1 of each year)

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

## Users

The Users section lists every user with their role and creation date. Admins create and manage users here.

### Adding a User

Click **+ Add User**, enter a username (at least 2 characters) and password (at least 8 characters), and pick a role. The new user can log in immediately.

### Roles

Dosh supports two roles:

- **Admin** — full access to all features. The first user created during setup is always an admin.
- **Read-only** — can log in and view only the Budget, Ledger, and Reports pages. Read-only users cannot create, edit, delete, or import anything anywhere in the app, and have no access to Rules, Settings, Users, the Audit log, receipts, or CSV import. This is useful for sharing your finances with an accountant, a partner, or an AI assistant without granting edit access.

Admins can promote a read-only user to admin (**Make Admin**), or demote an admin to read-only (**Make Read-only**), from the Settings → Users list. You can't change your own role or delete your own account. Demoting a user immediately invalidates their active sessions, forcing them to re-authenticate with reduced access. Dosh prevents demoting or deleting the last remaining admin.

Sessions last 90 days.

### Passwords

Admins can change any user's password (including their own) with **Change Password** in the Users list. Changing your own password asks for your current password first. Changing a password signs that user out of all sessions.

If a user is **locked out** and cannot log in, use the CLI reset script to reset their password directly against the database:

**Development:**
```bash
cd backend && npm run reset-password -- <username>
```

**Docker (production):**
```bash
docker exec -it dosh node --experimental-sqlite /app/backend/dist/scripts/resetPassword.js <username>
```

The script prompts for the new password without echoing it, so it doesn't end up in your shell history or process list (`-it` is needed for the prompt). The new password must be at least 8 characters. The script invalidates all existing sessions for the user, forcing a fresh login.

## Read-only API

The **Read-only API** section (visible to admins only) lets you generate a static Bearer token for read-only external access to your budget data. The token can be used by any external tool or script that needs to read your budget without logging in.

### Generating a Token

Click **Generate Token**. A 64-character hex token is generated in your browser and saved immediately. Only tokens in this format are accepted. It is shown masked by default — click **Reveal** to see the full value, and **Copy** to copy it to your clipboard.

Click **Regenerate Token** at any time to invalidate the old token and issue a new one.

### Using the Token

Pass the token as a `Bearer` header on requests to the read-only endpoints:

```
Authorization: Bearer <your-token>
```

See [API Reference → Read-only API](API-Reference#read-only-api) for the available endpoints and response shapes.

> The token grants read-only access to accounts, budget data, and transactions only. It cannot be used to create, edit, or delete anything, and provides no access to users, settings, rules, or reports.

## Audit Log

All actions in Dosh are recorded in an audit log. To view it, go to **Settings → Audit Log** and click **View Log**. The log shows:

- **Time**
- **User**
- **Event** (e.g. transaction created, budget updated, user login)
- **Details** — what was affected (account name, category name, amounts, etc.)
- **IP** — the client IP address of the device that performed the action

Use the search box, or the filters for date range, user and event type, to narrow the list.

The audit log is read-only and only admins can view it.

### Failed Login Attempts

Failed login attempts are recorded in the audit trail. Each failed attempt logs the username that was used and the client IP address, making it possible to detect brute-force or unauthorised access attempts.

## System

Shows the running Dosh **Version**, server **Uptime**, and **Database size**.
