# Getting Started

## First Run

On your first visit to Dosh, you'll be taken through a short setup wizard:

1. **Create your account** — Enter a username (at least 2 characters) and a password (at least 8 characters), then confirm the password. This becomes the first user, and is always an admin.
2. **Starting accounts** — Two accounts are created automatically: *Spending* (transactional) and *Emergency* (savings). You can rename or delete these later.

After setup you're taken to the login page. Log in and you'll land on the Budget page for the current week.

## Adding Accounts

Go to **Ledger** and click **+ Add Account** (on mobile, tap the **+** button and choose **Add Account**). You'll be asked for:

- **Account Name** — e.g. "Everyday", "Credit Card", "Emergency Fund"
- **Type** — `Transactional`, `Savings`, or `Debt`
- **Goal** and **Target Date** — For savings accounts, an optional target balance and month/year shown on the Goals report.
- **Starting Balance** and **As of date** — The account's balance on a given date. This is recorded as a special Starting Balance transaction and used as the base for all future balance calculations.
- **Notes** — Optional description or account number.

Savings and debt accounts automatically get a matching budget category. See [Accounts](Accounts) for more detail on account types and reconciliation.

## Setting Up Your Budget

Go to **Budget**. Your budget is organised into **groups** (e.g. "Living Expenses", "Bills") containing **categories** (e.g. "Groceries", "Rent").

### Create a Group

On desktop, click the **+** in the header of the budget table (or in the **Income** table header for an income group). On mobile, tap the **+** button and choose **Add Group** or **Add Income Group**. Give it a name. Groups can be reordered by dragging on desktop.

### Create a Category

On desktop, click the **+** on a group's row. On mobile, tap the **+** button, choose **Add Category**, and pick a group. You'll set:

- **Name** — e.g. "Groceries"
- **Budget Amount** — How much you want to budget each period (not used for income categories)
- **Period** — How often this budget resets:
  - **Weekly** — resets at the start of each week (Sunday, or Monday if you change the week start day)
  - **Fortnightly** — resets every two weeks
  - **Monthly** — resets on the 1st of each month
  - **Quarterly** — resets every three months (January, April, July, October)
  - **Annually** — resets in Week 1 of each year
- **Notes** — Optional

For a zero-based budget, aim to give every dollar of income a job. The footer shows your **Total weekly allocation** so you can compare it with your weekly income.

See [Budget](Budget) for a full explanation of how spent and balance are calculated per period.

## Adding Transactions

Go to **Ledger** and click **+ Add** in the Transactions header (on mobile, tap the **+** button and choose **Add Transaction**). Enter:

- **Date**
- **Type** — **Debit** (money out), **Credit** (money in), **Transfer**, or **Starting Balance**
- **Account**
- **Payee** — autocompletes from previous payees
- **Amount** — always entered as a positive number; the type decides whether it's money in or out
- **Category** — assign to a budget category, or click **Split** to spread it across several

Alternatively, import transactions from a CSV file using the import (upload) icon in the Transactions header, or **Import Transactions** on mobile. See [CSV Import](CSV-Import).

## Navigation

- **Desktop:** Sidebar on the left with links to Budget, Ledger, Rules, Reports and Settings. The audit log is opened from Settings.
- **Mobile:** Bottom navigation bar with Budget, Ledger and Reports; **More** opens Rules and Settings.

Read-only users only see Budget, Ledger and Reports.

Use the arrows at the top of the Budget page to step forward/back through weeks. Click the week label (e.g. "Week 15") to jump back to the current week.
