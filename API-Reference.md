# API Reference

All endpoints are prefixed with `/api`. All routes require an authenticated session cookie except where noted.

- Money amounts are always **integer cents** (e.g. `150025` = $1500.25).
- Request and response bodies are JSON and use **camelCase** field names, except where a response returns database rows directly (shown as `snake_case`).
- Dates are `YYYY-MM-DD` strings. `weekStart` is the first day of a budget week (a Sunday, or a Monday if the week start day is set to Monday).
- Invalid input returns `400 { error, issues? }`; missing records return `404 { error }`.

---

## Authentication

### `GET /api/setup/status`
Returns `{ needsSetup }` — `true` until the first user has been created.
No authentication required. Useful as a health check.

### `POST /api/setup/init`
Creates the first (admin) user and the default *Spending* and *Emergency* accounts. Returns `403` once setup is complete.
No authentication required.

**Body:** `{ username, password }` — username 2–64 characters, password at least 8.

### `POST /api/auth/login`
Creates a session and sets a 90-day `httpOnly` session cookie. Returns `{ ok, user: { id, username } }`, or `401` for invalid credentials (failed attempts are written to the audit log).

**Body:** `{ username, password }`

### `POST /api/auth/logout`
Ends the session and clears the cookie.

### `GET /api/auth/me`
Returns `{ user: { id, username, role } }` for the current session.

---

## Users

### `GET /api/users`
Returns all users: `[{ id, username, role, created_at }]`.

### `POST /api/users`
Creates a new user. Returns `201 { id, username, role }`, or `409` if the username is taken.

**Body:** `{ username, password, role? }` — `role` is `"admin"` (default) or `"readonly"`.

### `PUT /api/users/:id/password`
Sets a user's password (at least 8 characters). All existing sessions for that user are invalidated.

**Body:** `{ password, currentPassword? }` — `currentPassword` is required when changing your own password.

### `PUT /api/users/:id/role`
Changes a user's role. Sessions for the target user are invalidated if the role is changed to `readonly`. Returns `400` when demoting the last remaining admin.

**Body:** `{ role }` — `"admin"` or `"readonly"`.

### `DELETE /api/users/:id`
Deletes a user. You cannot delete your own account or the last remaining admin. The user's audit log entries are kept (by username).

### Read-only users

Users with role `readonly` are enforced server-side: any non-GET request (other than `POST /api/auth/logout`) returns `403`, as does any GET outside the allowlisted endpoints `/api/auth/me`, `/api/budget`, `/api/transactions`, `/api/accounts`, `/api/payees`, and `/api/reports`.

---

## Settings

### `GET /api/settings`
Returns all settings as a key/value object, e.g. `{ "week_start_day": "0", "date_format": "DD/MM/YYYY" }`.

### `PUT /api/settings/:key`
Updates a setting. Unknown keys and invalid values return `400`.

**Body:** `{ value }` — always a string:

| Key | Values |
|-----|--------|
| `week_start_day` | `"0"` (Sunday) or `"1"` (Monday) |
| `date_format` | `DD/MM/YY`, `DD/MM/YYYY`, `MM/DD/YY`, `MM/DD/YYYY`, `YY/MM/DD`, `YYYY/MM/DD`, `YY/DD/MM`, `YYYY/DD/MM` |
| `ai_api_token` | The Bearer token for the [Read-only API](#read-only-api) |

### `GET /api/system/info`
Returns `{ version, uptimeSeconds, dbSizeBytes }`.

---

## Accounts

### `GET /api/accounts`
Returns open accounts with calculated balances: `[{ id, name, type, currentBalance, notes, sortOrder, goalAmount, goalTargetDate, closedAt, startingBalanceDate }]`.

**Query params:** `includeClosed=true` to include closed accounts.

### `POST /api/accounts`
Creates an account. Savings and debt accounts also get a linked budget category. Returns `201 { id }`.

**Body:** `{ name, type, startingBalance?, startingBalanceDate?, notes?, sortOrder?, goalAmount?, goalTargetDate? }`

- `type`: `transactional` | `savings` | `debt`
- A non-zero `startingBalance` creates a Starting Balance transaction dated `startingBalanceDate` (default today)
- `goalTargetDate` is `YYYY-MM`

### `PUT /api/accounts/:id`
Updates an account.

**Body:** `{ name, type, notes?, sortOrder?, goalAmount?, goalTargetDate?, startingBalanceDate? }` — `startingBalanceDate` moves the account's Starting Balance transaction.

### `PATCH /api/accounts/reorder`
Bulk updates sort order.

**Body:** `[{ id, sortOrder }]`

### `POST /api/accounts/:id/reconcile`
Creates a reconciliation adjustment transaction for the difference between `actualBalance` and the account's balance as of `date`. Returns `{ ok, adjustment, transactionId? }` (no transaction when `adjustment` is `0`).

**Body:** `{ actualBalance, date? }` — `actualBalance` in cents; `date` defaults to today.

### `POST /api/accounts/:id/close`
Closes an account. An account with a positive balance needs `transferToAccountId` (the balance is transferred there first); an account with a negative balance can't be closed. Closing a debt account hides its linked category.

**Body:** `{ transferToAccountId? }`

### `POST /api/accounts/:id/reopen`
Reopens a closed account (and restores a debt account's linked category).

### `DELETE /api/accounts/:id`
Deletes an account (soft delete — transactions are kept) and removes its linked budget category.

---

## Budget

### `GET /api/budget/week/:weekStart`
Returns the full budget for a given week.

**Query params:** `showHidden=true` to include archived categories.

**Response:**
- `groups` — spending groups, each with `categories: [{ id, name, period, budgetedAmount, weeklyEquivalent, spent, covers, coversGiven, sweeps, sweepIns, transfers, rolledIn, rolledInFrom: [{ id, amount, sourceWeekStart }], rolledOut, rolloverIdOut, balance, isOverspent, notes, sortOrder, catchUp, isInvestment, periodStart, periodEnd, adjustments }]`. `transfers` is the net of categorised transfers in the period. `adjustments` lists each cover, sweep and categorised transfer: `[{ kind, amount, counterpart, undoTransactionId }]` with `kind` `covered` | `covering` | `sweptOut` | `sweptIn` | `transferIn` | `transferOut`.
- `incomeGroups` — income categories with `received`
- `debtGroups` — debt categories with `spent` (paid), `balance`, `linkedAccountId`, `linkedAccountBalance`
- `savingsGroups` — savings categories with `contributed`, `balance`, `linkedAccountId`, `linkedAccountBalance`
- `investmentGroups` — investment categories with `ticker`, `spent`, `balance`, `isOverspent`
- `weekStart`, `totalWeeklyBudget`, `totalIncome`, `totalDebt`, `unallocated` (`totalIncome − totalWeeklyBudget`)

### `GET /api/budget/groups`
Returns all active groups: `[{ id, name, sort_order, is_income, is_debt, is_savings, is_investments }]`.

### `POST /api/budget/groups`
Creates a group.

**Body:** `{ name, isIncome? }`

### `PUT /api/budget/groups/:id`
Renames a group.

**Body:** `{ name, sortOrder? }`

### `DELETE /api/budget/groups/:id`
Deletes a group. Only succeeds if the group has no categories. Income, Debt, Savings and Investments groups can't be deleted.

### `PATCH /api/budget/groups/reorder`
Bulk updates group sort order.

**Body:** `[{ id, sortOrder }]`

### `GET /api/budget/categories`
Returns active categories: `[{ id, group_id, name, budgeted_amount, period, notes, sort_order, is_investment, ticker }]`.

**Query params:** `includeHidden=true` to include archived categories.

### `POST /api/budget/categories`
Creates a category. Returns `201 { id }`.

**Body:** `{ groupId, name, budgetedAmount, period, notes?, sortOrder?, catchUp?, catchUpWeekStart?, isUnlisted?, ticker? }`

- `period`: `weekly` | `fortnightly` | `monthly` | `quarterly` | `annually`
- `isUnlisted: true` archives the category
- Setting `ticker` marks the category as an investment

### `PUT /api/budget/categories/:id`
Updates a category. Takes the same body as create plus `effectiveWeekStart` — changes to `budgetedAmount` or `period` are recorded in budget history from that week (default: the current week). Savings and debt categories keep their account-controlled name and group.

### `DELETE /api/budget/categories/:id`
Deletes a category (soft delete — history is kept). System categories (including savings and debt categories) can't be deleted.

### `PATCH /api/budget/categories/reorder`
Bulk updates category sort order.

**Body:** `[{ id, sortOrder }]`

### `POST /api/budget/cover`
Covers an overspent category. Returns `400` if the category isn't overspent or an account source doesn't have enough balance.

**Body:**
```json
{
  "categoryId": 12,
  "weekStart": "2026-11-29",
  "destinationAccountId": 1,
  "sources": [
    { "kind": "account", "accountId": 2, "amount": 2000 },
    { "kind": "category", "categoryId": 7, "amount": 1500 }
  ]
}
```

Account sources transfer money into `destinationAccountId`; category sources move budget from another category.

### `DELETE /api/budget/cover/:id`
Undoes a cover — `:id` is an `undoTransactionId` from the budget response. Deletes both legs.

### `POST /api/budget/sweep`
Sweeps unspent balance from a category. The destination amounts must add up to `amount`, which can't exceed the category's balance.

**Body:**
```json
{
  "categoryId": 12,
  "weekStart": "2026-11-29",
  "amount": 5000,
  "sourceAccountId": 1,
  "destinations": [
    { "kind": "account", "id": 2, "amount": 3000 },
    { "kind": "category", "id": 7, "amount": 2000 }
  ]
}
```

### `DELETE /api/budget/sweep/:id`
Undoes a sweep — `:id` is an `undoTransactionId` from the budget response. Deletes both legs.

### `POST /api/budget/rollover`
Rolls a category's balance (positive or overspent) forward into its next period. Rolling forward again in the same period adds to the existing rollover. Returns `{ ok, id, amount, destPeriodStart }` — `amount` is signed (negative for overspending).

**Body:** `{ categoryId, weekStart, amount }` — `amount` is positive and can't exceed the absolute balance.

### `DELETE /api/budget/rollover/:id`
Undoes a rollover (`rolloverIdOut` or a `rolledInFrom[].id` from the budget response), removing its full combined amount.

---

## Transactions

### `GET /api/transactions`
Returns `{ total, items }`, newest first. Each item includes the account and category names, `type`, transfer pair details, investment fields, `receipt_count` and `splits: [{ id, category_id, category_name, amount, note }]`.

**Query params:**
- `startDate`, `endDate`
- `accountId`, `categoryId` (also matches split lines), `payee`
- `noPayee=true`, `uncategorised=true`, `hasReceipts=true`, `duplicates=true`
- `search` — matches payee, description, account and category names, and amounts
- `limit` (default `100`, clamped to 1–500), `offset`

### `GET /api/transactions/payees`
Returns the distinct payee names used on transactions, sorted.

### `GET /api/transactions/uncategorised-count`
Returns `{ count }` of regular transactions with no category or splits.

### `POST /api/transactions`
Creates a transaction. Rules are applied unless `ignoreRules` is `true` or `splits` are given. Returns `201 { id }` (`{ id, pairedId }` for a transfer).

**Body:**
```json
{
  "date": "2026-03-01",
  "accountId": 1,
  "payee": "Woolworths",
  "description": null,
  "amount": -8500,
  "categoryId": null,
  "type": "transaction",
  "splits": [
    { "categoryId": 3, "amount": -6000, "note": "Groceries" },
    { "categoryId": 7, "amount": -2500, "note": "Cleaning" }
  ],
  "ignoreRules": false
}
```

- `amount` is signed: negative for money out, positive for money in
- `type`: `transaction` (default) | `transfer` | `starting_balance`
- Transfers: set `transferToAccountId` to create both legs. `payee` is ignored; each leg's payee is set to the other account's name. Optionally set `categoryId` (an expense category) and `transferCategoryLeg` (`from` | `to`, default `to`) to categorise one leg
- `splits` needs at least two lines; the parent `categoryId` is ignored
- Investment fields: `investmentTicker`, `investmentQuantity` (negative for sells), `investmentTradeValueCents`, `investmentFeeCents`

### `PUT /api/transactions/:id`
Updates a transaction. Same body as create. For a paired transfer, `transferToAccountId` moves the other leg, and both legs' payees are reset to each other's account names. Changing `type` to `transfer` retypes this transaction only; changing a transfer to `transaction` deletes its paired leg. Cover transactions only accept changes to `date` (both legs) and `accountId`.

### `DELETE /api/transactions/:id`
Deletes a transaction. Transfers, covers and sweeps delete both legs.

### `POST /api/transactions/bulk-delete`
Deletes up to 500 transactions, including the paired legs of transfers, covers and sweeps. Returns `{ ok, deleted }`.

**Body:** `{ ids: number[] }`

---

## Receipts

### `GET /api/receipts/:transactionId`
Lists a transaction's receipts: `[{ id, transaction_id, filename, mime_type, size, created_at }]`.

### `POST /api/receipts/:transactionId`
Uploads a receipt as `multipart/form-data` (one file). JPEG, PNG, WebP, GIF and PDF up to 10 MB.

### `GET /api/receipts/:transactionId/:receiptId`
Returns the receipt file.

### `DELETE /api/receipts/:transactionId/:receiptId`
Deletes a receipt.

---

## CSV Import

### `POST /api/import/preview`
Parses CSV text and returns `{ rows, accountName }`, each row `{ date, payee, description, amount, raw, isDuplicate, existingId?, skip }`. Duplicates are pre-marked `skip: true`.

**Body:**
```json
{
  "csvText": "Date,Description,Amount\n01/03/2026,WOOLWORTHS,-85.00",
  "hasHeader": true,
  "accountId": 1,
  "dateFormat": "DD/MM/YYYY",
  "mapping": { "date": 0, "description": 1, "amount": 2 }
}
```

- `dateFormat`: `DD/MM/YYYY` (default) | `MM/DD/YYYY` | `YYYY-MM-DD`
- `mapping` holds zero-based column indexes: `date` (required), `payee?`, `description?`, and either `amount` or `debit`/`credit`

### `POST /api/import/confirm`
Imports the rows not marked `skip`, applying rules to each. Returns `{ imported }`.

**Body:** `{ accountId, rows: [{ date, payee, description, amount, skip }] }`

---

## Rules

### `GET /api/rules`
Returns all rule groups with nested rules, conditions, and actions.

### `POST /api/rules/groups`
Creates a rule group. Returns `201 { id }`.

**Body:** `{ name }`

### `PUT /api/rules/groups/:id`
Renames a rule group.

**Body:** `{ name }`

### `DELETE /api/rules/groups/:id`
Deletes a rule group and all of its rules.

### `POST /api/rules`
Creates a rule. Returns `201 { id }`.

**Body:** `{ groupId, name, conditionLogic, isEnabled, conditions: [{ field, operator, value }], actions: [{ field, value }], force? }`

- `conditionLogic`: `AND` | `OR`
- Condition `field`: `date` | `account` | `payee` | `description` | `category` | `amount`; `operator`: `is` | `is_not` | `contains` | `starts_with` | `ends_with` (`amount`, `account` and `category` support only `is` / `is_not`)
- Action `field`: `date` | `account` | `payee` | `description` | `category` | `amount` | `type` (`type` only accepts `transfer`)
- `account` and `category` values are IDs (as strings); `amount` values are dollars (e.g. `"23.99"`)
- Returns **409** `{ error, conflictingRuleId }` if the rule conflicts with another enabled rule. Resend with `force: true` to save anyway.

### `PUT /api/rules/:id`
Updates a rule. Same body and 409 behaviour as create; the conflict check is skipped when conditions, logic and actions are unchanged.

### `DELETE /api/rules/:id`
Deletes a rule and its conditions/actions.

### `POST /api/rules/:id/run`
Applies a single enabled rule to all regular transactions without Ignore Rules. Returns `{ updatedCount }`.

### `POST /api/rules/run`
Applies all enabled rules to all regular transactions without Ignore Rules. Returns `{ updatedCount }`.

---

## Reports

Year-based reports take `year=YYYY` and return `400` without it.

### `GET /api/reports/years`
Returns the years that have transaction data, newest first.

### `GET /api/reports/budget-start`
Returns `{ month: "YYYY-MM" | null }`: the first month where budgeting was in full swing (spending in at least half as many categories as the busiest month). Used as the start of the Spending report's weekly average.

### `GET /api/reports/spending?year=YYYY`
Category spending totals by month.

### `GET /api/reports/income?year=YYYY`
Income category totals by month.

### `GET /api/reports/overspend?year=YYYY`
One row per category that overspent during the year, with annual budget, spent and total overspend.

### `GET /api/reports/payees?year=YYYY`
Income and expense totals per payee per month.

### `GET /api/reports/invsout?year=YYYY&accountId=N`
Monthly money in vs out: `[{ month, income_cents, expense_cents }]`. `accountId` is optional.

### `GET /api/reports/networth`
All-time monthly balance history for each open account, plus net worth including investment holdings: `{ accounts, netWorth }`.

### `GET /api/reports/goals`
Savings goals and active debts, each with balance history and a projection.

---

## Investments

### `GET /api/investments/holdings`
Returns `{ holdings, totalMarketValueCents, lastUpdated }`, each holding `{ ticker, name, quantity, costBasisCents, priceCents, marketValueCents, gainLossCents, ... }`.

### `GET /api/investments/history`
Portfolio value over time: `{ chartData, tickers }`.

### `POST /api/investments/prices/refresh`
Fetches the latest prices for all held tickers and recalculates cost basis. Prices also refresh hourly in the background.

---

## Payees

### `GET /api/payees`
Returns saved payees for autocomplete: `[{ id, name }]`.

---

## Audit

### `GET /api/audit`
Returns audit log entries, newest first.

**Query params:** `startDate`, `endDate`, `userId`, `eventType`, `search`, `limit` (default `100`, max `500`), `offset`

---

## Read-only API

These endpoints use a static Bearer token instead of a session cookie and provide read-only access to accounts, budget data, and transactions. Generate the token from **Settings → Read-only API** (admin only).

```
Authorization: Bearer <your-token>
```

A missing or invalid token returns `401 Unauthorized`. The token cannot be used on any other endpoint — all other routes require a session cookie.

Money amounts are **integer cents** throughout.

### `GET /api/ai/snapshot`

Returns accounts, the full budget for a given week, and the last 90 days of transactions in a single response.

**Query params:**
- `week` *(optional)* — `YYYY-MM-DD` week start date. Defaults to the current week.

**Response:**
```json
{
  "generatedAt": "2026-05-19T10:00:00.000Z",
  "weekStart": "2026-05-18",
  "accounts": [
    {
      "id": 1,
      "name": "Everyday",
      "type": "transactional",
      "currentBalanceCents": 234500,
      "notes": null,
      "goalAmountCents": null,
      "goalTargetDate": null
    }
  ],
  "budget": { ... },
  "transactions": [
    {
      "id": 42,
      "date": "2026-05-17",
      "account": "Everyday",
      "payee": "Woolworths",
      "description": null,
      "amountCents": -8500,
      "group": "Living",
      "category": "Groceries",
      "type": "transaction"
    }
  ]
}
```

- `accounts` — all active, open accounts with current balances
- `budget` — full budget week in the same shape as `GET /api/budget/week/:weekStart`
- `transactions` — last 90 days, excluding transfers and starting-balance entries

### `GET /api/ai/transactions`

Filterable, paginated transaction history.

**Query params:**
- `startDate` — `YYYY-MM-DD`
- `endDate` — `YYYY-MM-DD`
- `accountId` — filter to a specific account
- `categoryId` — filter to a specific category
- `limit` — max records to return (default `500`, max `1000`)
- `offset` — pagination offset (default `0`)

**Response:**
```json
{
  "total": 312,
  "limit": 500,
  "offset": 0,
  "transactions": [ ... ]
}
```

Transfers and starting-balance entries are excluded.
