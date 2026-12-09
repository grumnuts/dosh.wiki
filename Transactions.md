# Transactions

## Adding a Transaction

Go to **Ledger** and click **+ Add** in the Transactions header. On mobile, tap the **+** button and choose **Add Transaction**. Fields:

| Field | Description |
|-------|-------------|
| **Date** | Transaction date |
| **Type** | **Debit** (money out), **Credit** (money in, e.g. income or a refund), **Transfer**, or **Starting Balance** (new transactions only) |
| **Account** | The account the transaction belongs to |
| **Transfer To** | Transfers only: the account receiving the money |
| **Payee** | Who you paid or received from. Autocompletes from previous payees. Not shown for transfers — see [Transfers](#transfers) |
| **Description** | Optional additional note |
| **Amount ($)** | Always entered as a positive number — the type decides the direction |
| **Category (optional)** | The budget category this transaction affects. The list shows each category's current balance. Click **Split** to split it across categories. For transfers, only expense categories can be chosen — see [Categorised transfers](#categorised-transfers) |
| **Ignore rules** | When enabled, automatic rules are not applied to this transaction on save |

Saving the transaction updates the account balance and the budget category's spent total immediately. A credit to an expense category (e.g. a refund) reduces that category's spent amount.

### Investment Transactions

When a transaction uses an investment category, extra fields appear:

| Field | Description |
|-------|-------------|
| **Ticker** | The traded instrument. Only asked for when the category has no ticker — otherwise the category's ticker is used. |
| **Quantity** | Units bought (Debit) or sold (Credit). Buys increase holdings; sells reduce holdings. |
| **Trade value** | The value of the shares/units before fees. If left blank, Dosh infers it from the cash amount and fee. |
| **Fee** | Brokerage or transaction fee paid for the trade. |

The transaction **Amount** remains the actual cash movement in the account. For example, a $1,000 buy with a $5 brokerage fee should usually be entered as a $1,005 outflow, with trade value `$1,000` and fee `$5`.

If the description is empty, Dosh fills it in, e.g. *Bought 10 VAS.AX*. Fees are included in investment cost basis and total gain/loss. Sells reduce the remaining holding's cost basis proportionally using average cost.

### Ignore Rules

Each transaction has an **Ignore Rules** toggle. When turned on, the rules engine skips that transaction entirely — no automatic field updates (category, payee, description, etc.) will be applied when saving. This is useful for one-off transactions where you want full manual control and don't want a matching rule to override your input.

## Transaction Types

| Type | Description |
|------|-------------|
| `transaction` | A normal income or expense (**Debit** or **Credit** in the form) |
| `transfer` | A movement of money between two accounts |
| `cover` | An overspend cover — created from the Budget page to move money into an overspent category |
| `sweep` | A sweep of unspent budget — created from the Budget page |
| `starting_balance` | An account's opening balance, created when you set a starting balance |

Starting balance transactions do **not** affect budget categories. Transfers only do when they're [categorised](#categorised-transfers).

## Split Transactions

A single transaction can be split across multiple budget categories. For example, a supermarket purchase of $150 might include $100 groceries and $50 household items.

To add splits:
1. Open the transaction form (a Debit or Credit)
2. Click **Split** next to the category field — or choose **Split...** from the inline category dropdown in the transaction list
3. Choose a category and amount for each line (at least two); use **+ Add split** for more lines
4. The split amounts must add up to the transaction amount — a running total shows what's left to allocate

Each split counts towards its own category's spent total. Click **Remove split** to go back to a single category. Filtering the transaction list by category includes split transactions with a matching line.

## Transfers

A transfer moves money between two accounts. Choose **Transfer** as the type, pick the **Account** the money leaves and the **Transfer To** account. When you create a transfer:

- A debit is created on the source account
- A matching credit is created on the destination account
- Each leg's payee is set automatically to the account on the other side: the debit is named after the account the money went to, and the credit after the account it came from. There's no Payee field for transfers
- Both are linked as a transfer pair — editing the date, description or amount updates both legs (and their payees, if you change an account), and deleting one deletes both
- Neither affects any budget category, unless you categorise it

### Categorised transfers

A transfer can be tagged with an **expense category** so it counts towards that category's balance. This is useful when spending is funded from savings — for example, a holiday paid for on your everyday card and topped up from a holiday savings account, before or after the spending happens.

- Pick the **Category** on the transfer, then choose whether it applies to the **From account** or the **To account** leg. Only that leg is categorised
- Money transferred **in** on the categorised leg adds to the category's balance; money transferred **out** takes from it
- The transfer counts in the period its date falls in, by the category's own period
- Categorised transfers aren't counted as spending, so they don't appear in spending reports. They're listed in the category's [balance breakdown](Budget#balance-breakdown) and details view as **Transfer from …** or **Transfer to …**

Example: a $70 holiday purchase on your everyday account is categorised to an annual *Holiday* category with $0 budgeted, so it's $70 overspent. Transferring $70 from your holiday savings account to the everyday account, categorised to *Holiday* on the To leg, brings the balance back to $0.00.

You can also change an existing transaction's type to **Transfer** when editing it — for example, an imported credit card repayment. This retypes that transaction only (its category is cleared) and doesn't create a matching leg. Changing a transfer back to Debit or Credit removes its paired leg. A single-leg transfer like this keeps its own payee, and the Payee field stays available when editing it.

Transfers, covers and sweeps are shown in grey in the transaction list.

## Covers and Sweeps

Covers and sweeps are created from the [Budget](Budget) page. Those that move money to or from an account appear in the ledger as a pair of transactions. Clicking a cover opens a **Cover Transfer** view where you can only change the date (applied to both legs) or the account, or delete it. Deleting a cover or sweep removes both legs and restores the category balances. You can also undo them from the category's details view on the Budget page.

## Receipts

Attach receipts to a saved transaction: open it and click **+ Attach** in the Receipts section. JPEG, PNG, WebP, GIF and PDF files up to 10 MB are supported, and a transaction can have several. Click a receipt to open it in a new tab, or delete it with its **×**. Receipts are stored in the Dosh database.

Transactions with receipts show a paperclip icon in the list.

## Editing & Deleting

Click any transaction row to open the edit form. Changes take effect immediately and update the account balance and budget totals. If a transaction uses an archived category, that category remains shown while editing but is not offered as a new category choice.

You can also set a transaction's category directly from the inline category dropdown in the list.

**Delete** (after a confirmation) permanently removes the transaction, reversing its effect on the account balance and any budget category it was assigned to.

## Bulk Edit

Select multiple transactions using the checkboxes. The Transactions header shows how many are selected, with:

- **Edit** — tick the fields you want to change and set a new value for each: **Date**, **Account**, **Payee**, **Description**, **Amount**, **Category** (including *Uncategorised*) and **Ignore Rules**. Unticked fields are left alone.
- **Delete** — remove all selected transactions at once (after a confirmation). For transfers, covers and sweeps, the paired leg is deleted too.
- **Clear** — deselect everything

## Filtering & Search

The transaction list supports filtering by:

- **Date range** — From/To dates, with quick presets for This week, Last week, This month, Last month
- **Account** — searchable dropdown; shows all open accounts
- **Category** — searchable dropdown
- **Payee** — searchable dropdown; sourced from all transactions; includes a **No payee** option to show only transactions with no payee set
- **Search** — matches payee, description, account name, and category name; also matches amounts (e.g. searching "42.50" finds transactions of that value)
- **Has receipts** — filters to transactions with at least one receipt attachment
- **Possible duplicates** — filters to transactions that share the same date, amount, account, and payee as at least one other transaction in the same account; useful for catching accidental double-entries after CSV imports; transfer transactions are excluded from this filter

Each filter has a clear button (×) to reset it individually. Use the search icon to open the search box. Transactions are paginated (100 per page). Use the pagination controls to navigate.

On **mobile**, the filter icon opens a modal with all filter fields. On **desktop**, filters appear inline below the transactions header. Tapping an account row on mobile instantly filters the transaction list to that account without opening the filter modal. Closing the desktop filter panel clears all active filters.

## Uncategorised Transactions

A badge in the transactions header shows the count of transactions that have no category assigned. Click it to filter to uncategorised transactions and assign them. The filter clears itself once the last one is categorised.

