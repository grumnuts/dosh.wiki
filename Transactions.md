# Transactions

## Adding a Transaction

Go to **Accounts**, select an account, and click **+ Transaction**. Fields:

| Field | Description |
|-------|-------------|
| **Date** | Transaction date |
| **Payee** | Who you paid or received from. Autocompletes from previous payees. |
| **Description** | Optional additional note |
| **Amount** | Positive = money in, negative = money out |
| **Category** | The budget category this transaction affects |
| **Ignore Rules** | When enabled, automatic rules are not applied to this transaction on save |

Saving the transaction updates the account balance and the budget category's spent total immediately.

### Investment Transactions

When a transaction uses an investment category, extra fields appear:

| Field | Description |
|-------|-------------|
| **Ticker** | The traded instrument. If the budget category has a ticker, Dosh fills this automatically. |
| **Quantity** | Units bought or sold. Buys increase holdings; sells reduce holdings. |
| **Trade value** | The value of the shares/units before fees. If left blank, Dosh infers it from the cash amount and fee. |
| **Fee** | Brokerage or transaction fee paid for the trade. |

The transaction **Amount** remains the actual cash movement in the account. For example, a $1,000 buy with a $5 brokerage fee should usually be entered as a $1,005 outflow, with trade value `$1,000` and fee `$5`.

Fees are included in investment cost basis and total gain/loss. Sells reduce the remaining holding's cost basis proportionally using average cost.

### Ignore Rules

Each transaction has an **Ignore Rules** toggle. When turned on, the rules engine skips that transaction entirely — no automatic field updates (category, payee, description, etc.) will be applied when saving. This is useful for one-off transactions where you want full manual control and don't want a matching rule to override your input.

## Transaction Types

| Type | Description |
|------|-------------|
| `transaction` | A normal income or expense |
| `transfer` | A movement of money between two accounts |
| `cover` | An overspend cover — moves money from savings to zero out a category |
| `starting_balance` | Created automatically when you set an account's starting balance |

Transfers and starting balance transactions do **not** affect budget categories.

## Split Transactions

A single transaction can be split across multiple budget categories. For example, a supermarket purchase of $150 might include $100 groceries and $50 household items.

To add splits:
1. Open the transaction form
2. Click **+ Split**
3. Add a category and amount for each split line
4. The split amounts should sum to the total transaction amount

Each split line can have its own category and an optional note. The parent transaction's category field is left blank when splits are used.

## Transfers

A transfer moves money between two accounts without affecting the budget. When you create a transfer:

- A debit is created on the source account
- A matching credit is created on the destination account
- Both are linked as a transfer pair
- Neither affects any budget category

Transfers are shown in grey in the transaction list.

## Editing & Deleting

Click any transaction row to open the edit form. Changes take effect immediately and update the account balance and budget totals. If a transaction uses an archived category, that category remains shown while editing but is not offered as a new category choice.

Deleting a transaction reverses its effect on the account balance and any budget category it was assigned to.

## Bulk Edit

Select multiple transactions using the checkboxes, then use the **Bulk Edit** toolbar to:

- **Reassign category** — apply a single category to all selected transactions
- **Toggle Ignore Rules** — enable or disable the Ignore Rules flag on all selected transactions at once
- **Delete** — remove all selected transactions at once

> **Note:** Cover transactions cannot be bulk deleted. If your selection includes covers, the delete will be blocked. Delete cover transactions individually — this ensures both legs of the cover are removed and the category balance is correctly restored.

## Filtering & Search

The transaction list supports filtering by:

- **Date range** — with quick presets for This Week, Last Week, This Month, Last Month
- **Account** — searchable dropdown; shows all open accounts
- **Category** — searchable dropdown
- **Payee** — searchable dropdown; sourced from all transactions; includes a **No payee** option to show only transactions with no payee set
- **Search** — matches payee, description, account name, and category name; also matches amounts (e.g. searching "42.50" finds transactions of that value)
- **Has receipts** — filters to transactions with at least one receipt attachment
- **Possible duplicates** — filters to transactions that share the same date, amount, account, and payee as at least one other transaction in the same account; useful for catching accidental double-entries after CSV imports; transfer transactions are excluded from this filter

Each filter has a clear button (×) to reset it individually. Transactions are paginated (100 per page). Use the pagination controls to navigate.

On **mobile**, the filter icon opens a modal with all filter fields. On **desktop**, filters appear inline below the transactions header. Tapping an account row on mobile instantly filters the transaction list to that account without opening the filter modal. Closing the desktop filter panel clears all active filters.

## Uncategorised Transactions

A badge in the transactions header shows the count of transactions that have no category assigned. Click it to filter to uncategorised transactions and assign them.
