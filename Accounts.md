# Accounts

Accounts live on the **Ledger** page, above the transaction list. On desktop, summary cards show your **Net Worth** (all open accounts plus the current value of your investment holdings) and the totals for **Transactional**, **Savings** and **Debt** accounts.

## Account Types

| Type | Description |
|------|-------------|
| **Transactional** | Everyday spending accounts (checking, debit). Transactions here flow through budget categories. |
| **Savings** | Emergency funds, savings goals. Can have a goal amount and target date shown in the Goals report. A budget category is created automatically — see [Savings Budget Categories](#savings-budget-categories). |
| **Debt** | Credit cards, loans. Negative balances are normal here. A budget category is created automatically — see [Debt Budget Categories](#debt-budget-categories). |

## Account Balance

An account's balance is calculated as:

```
Balance = Sum of all transactions in the account (including its Starting Balance transaction)
```

For **debt** accounts, payments made from other accounts and categorised to the debt's budget category also reduce the balance — so you don't need to record a separate transfer into the debt account.

## Creating an Account

From the **Ledger** page, click **+ Add Account** (on mobile, tap the **+** button and choose **Add Account**):

- **Account Name** — e.g. "Everyday", "Credit Card"
- **Type** — Transactional, Savings, or Debt
- **Goal ($)** — For savings accounts: the target balance to display on the Goals report
- **Target Date** — For savings accounts: optional month and year by which you want to reach the goal
- **Starting Balance ($)** and **As of date** — The real-world balance of the account on a given date. A non-zero amount creates a *Starting Balance* transaction, which does not affect any budget category.
- **Notes** — Optional description or account number

When editing a debt account, the **Debt started** field changes the date of its Starting Balance transaction.

## Filtering Transactions by Account

Click any account row to filter the transaction list to that account. The selected account is highlighted and only its transactions are shown. Click the account row again (or clear the filter) to return to the full list.

To **edit** an account on desktop, click the pencil icon that appears on the right of the row on hover. On **mobile**, long-press an account row to open the account editor.

## Reordering Accounts

On desktop, drag the handle on any account row to reorder accounts. Order is saved immediately.

## Reconciliation

Reconciliation lets you correct your Dosh balance when it drifts from your bank's actual balance — for example, if a transaction was missed or entered incorrectly.

1. On desktop, click the **Reconcile** icon on the account row. On mobile, tap the **+** button, choose **Reconcile Account**, and pick the account.
2. Enter the **Actual Balance** from your bank statement and the **Date** it applies to (defaults to today)
3. Dosh compares it with the account's balance as of that date and creates an adjustment transaction for the difference

The adjustment uses the payee *Reconciliation* and the system **Reconciliation** category. It doesn't affect any budget category and is excluded from In vs Out reporting. If the balances already match, no transaction is created.

## Savings Goals

For savings accounts, you can set a **goal amount** — the target balance you're working toward. This appears on the [Goals report](Reports#goals) as a projected line alongside your actual balance history.

You can also set a **goal target date** (month and year). When set, the Goals report compares the projected trend against that date and shows **On track** or **Off track**, along with the weekly amount needed to reach the goal in time.

## Savings Budget Categories

When you create a **Savings** account, Dosh creates a matching category in the **Savings & Investments** section of the Budget page. Use it to plan how much you put aside each period:

- Set a **budgeted amount**, **period** and **notes** like any other category
- Transactions categorised to it count as **Contributed** for the period
- The row's **Balance** shows the savings account's current balance

Its name follows the account name and it can't be deleted from the Budget page. Closed savings accounts are hidden from the Budget page.

## Debt Budget Categories

When you create a **Debt** account, Dosh automatically creates a matching budget category in a **Debt Payments** section of the Budget page. This category is used to track how much you plan to pay toward that debt each period.

- Transactions categorised to a debt payment category reduce the debt account's balance, even when paid from another account.
- You can set the **budgeted amount**, **period** (weekly / fortnightly / monthly / quarterly / annually) and **notes**. The **Weekly** column shows its weekly equivalent, **Paid** shows payments this period, and **Outstanding** shows the account's balance.
- The category **cannot be renamed or deleted** from the Budget page — its name is controlled by the account name. To rename it, rename the account. To remove it, close or delete the account.
- Closing a debt account hides its linked debt budget category. Reopening the debt account restores the category.

This makes it easy to plan debt repayments alongside your other budget categories, without manually creating a separate category for each debt.

## Closing Accounts

Open the account editor and click **Close Account**:

- **Zero balance** — confirm and the account is closed.
- **Positive balance** — choose an account to transfer the funds to, then click **Transfer & Close**. Dosh records the transfer and closes the account.
- **Negative balance** — the account can't be closed until it's brought back to zero.

Closed accounts become read-only. All transactions are retained and the account's historical data remains accessible. Closed accounts are hidden from Portfolio status/progress reports such as Net Worth, Account Balances, and Goals; historical transaction-based Cashflow reports still include their transactions.

Closed accounts are hidden by default. Use the **Show closed** button in the Accounts header to reveal them. To reopen one, open its editor and click **Reopen Account**.

## Deleting Accounts

**Delete** in the account editor removes the account from Dosh (after a confirmation). Its transactions are kept for history, and any linked savings or debt budget category is removed. Close an account instead if you want to keep seeing its history.

## Mobile

On mobile, the Ledger page uses a **floating action button (FAB)** in the bottom-right corner. Tap it to expand a speed dial with options to add a transaction, import transactions, add an account, or reconcile an account.

The account list hides edit and reconcile buttons on mobile — use long-press to edit and the FAB to reconcile.
