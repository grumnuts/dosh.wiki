# Budget

The Budget page is the heart of Dosh. It shows your current week's budget across all groups and categories, with how much you've spent and what's left. The page is split into tables for spending groups, **Debt Payments**, **Savings & Investments** and **Income**.

## Zero-Based Budgeting

Every dollar of income is assigned to a category. The footer shows your **Total weekly allocation** — the sum of the **Weekly** column across spending, debt, savings and investment categories. Compare it with your weekly income: when they match, every dollar has a job.

## Budget Periods

Each category has its own period, independent of the weekly budget view:

| Period | Resets |
|--------|--------|
| Weekly | Every Sunday (or Monday, depending on your week start setting) |
| Fortnightly | Every two weeks, on a fixed two-week cycle |
| Monthly | 1st of each month |
| Quarterly | Every three months (Jan, Apr, Jul, Oct) |
| Annually | Week 1 of each year — the week the Budget page labels *Week 1* (the week containing the year's first Thursday) |

The budget view always shows one week, but each category's **Spent** and **Balance** reflect its own period — not just that week. Monthly and quarterly categories use the month or quarter that the viewed week starts in.

For example, a monthly "Groceries" category set to $600 shows cumulative spending for the entire calendar month, whichever week of that month you're viewing.

## Columns

| Column | Description |
|--------|-------------|
| **Category** | The category name, with its period shown as a badge (wk / fn / mo / qtr / yr) |
| **Budgeted** | The amount set for this category's period |
| **Weekly** | Weekly equivalent amount (see below) |
| **Spent** | Transactions assigned to this category within the current period, net of refunds/credits. Split transactions count only the portion allocated to the category |
| **Balance** | What's left — see the [balance formula](#sweep) below |

Balances are green when money is left, grey at exactly $0.00, orange when less than 20% of the budgeted amount remains, and red when overspent. **Spent** is red only when the category is actually overspent — spending above the budgeted amount that's been covered, rolled in or funded by a categorised transfer stays grey.

## Groups

Categories are organised into groups (e.g. "Living Expenses", "Bills"). Groups can be:

- Created and renamed
- Deleted, once all their categories have been removed
- Reordered by dragging on desktop
- Collapsed and expanded by clicking the group row — a chevron to the left of the group name indicates the current state

To **edit** a group on desktop, use the edit button that appears on the right of the group row on hover. On **mobile**, long-press the group row to open the group editor.

### Income

**Income groups** appear in their own **Income** table at the bottom of the page. Create one with the **+** in the Income table header (desktop) or **Add Income Group** in the mobile **+** menu. Income categories have a name, period and notes but no budgeted amount; the **Received** column shows money received in the category's current period. Income groups can't be deleted.

### Debt Payments

The **Debt Payments** section is a special group created and managed automatically. When you create a Debt account, a matching category appears here. These categories cannot be renamed or deleted from the Budget page — they are controlled by their corresponding account. See [Debt Budget Categories](Accounts#debt-budget-categories) for details.

When a debt account is closed, its matching Debt Payments category is hidden from the Budget page. Reopening the debt account restores the category.

### Savings & Investments

The **Savings & Investments** table consolidates savings accounts and investment categories into a single view:

- **Savings** — each open savings account has a linked category here, with a budgeted contribution, **Contributed** (transactions categorised to it this period) and **Balance** (the savings account's current balance). See [Savings Budget Categories](Accounts#savings-budget-categories).
- **Investments** — click **+** on the Investments group to **Add Investment**: a category with a **Ticker** (e.g. `VAS.AX`). Rows show the budgeted contribution, the amount invested this period, and the remaining balance.

Click a row to open its editor. The Debt Payments, Savings and Investments groups are built in and can't be deleted.

## Covers

When a category goes overspent (balance < 0), you can cover it from an account or another category's leftover balance using a **cover transfer**. Click the red **Cover** button on the row. On mobile, tap the category to open its details and tap **Cover**.

The **Cover Overspend** modal lists one or more **Sources**. Each source is either:

- An **Account** (e.g. savings) — money is transferred from that account into your spending account. Choose the receiving account under **Transfer to** if you have more than one transactional account. Both legs appear in the ledger as a cover transfer.
- A **Category** with money left over — budget moves from that category to the overspent one. No money changes account, so nothing appears in the ledger.

The first source defaults to a savings account with the full overspent amount. Use **+ Add source** to split the cover across several sources, or enter a **partial amount**. A category can be covered multiple times; each cover reduces the current overspend by the chosen amount. Covers are tagged to the week you're viewing and count for the category's whole period, so historical budget views remain accurate.

## Sweep

When a category has a positive balance (unspent budget), you can sweep the surplus somewhere else — the reverse of a cover. On desktop, click the green **Sweep** button on the row. On mobile, tap the category to open its details and tap **Sweep**.

The **Sweep Unspent** modal lets you:
- Choose which spending account to **Transfer from**
- Add one or more **Destinations**, each an **Account** (e.g. savings) or another **Category**, with an amount. The first destination defaults to the full available balance; use **+ Add destination** to split it.

The sweep reduces the category balance by the swept amount. Sweeps to an account create a pair of transactions in the ledger (shown in grey), ready to match when you import your next CSV; sweeps to a category only move budget.

**Balance formula:**
```
Balance = Budgeted - Spent + Covers - Sweeps + Transfers + Rolled in - Rolled out
```

Covers are net of any covers the category has given to other categories, and Sweeps are net of any sweeps the category has received. Transfers are [categorised transfers](Transactions#categorised-transfers): money in adds, money out subtracts. Rolled in and Rolled out are signed: rolled-forward overspending is negative, so it reduces the next period's balance and brings the source period back to zero.

### Balance breakdown

To see how a balance was calculated, hover over the **Balance** amount on desktop. The category details view (click or tap a category row) shows the same breakdown on every device. Each cover, sweep and rollover is listed on its own line, and the lines always add up to the balance shown:

```
Budgeted                    $740.00
Spent                      -$676.82
Covered by Car Maintenance   $20.00
Rolled in from wk of 15 Nov -$258.19
───────────────────────────────────
Balance                    -$175.01
```

Possible lines are **Covered by …**, **Covering …**, **Swept to …**, **Swept from …**, **Transfer from …**, **Transfer to …**, **Rolled in from wk of …** and **Rolled forward**. In the details view, every cover, sweep and rollover line has a **×**; to remove a categorised transfer, edit or delete it in the Ledger. Clicking it marks the line for undo: it's struck through and the balance shows the result. Click **↺** to keep it. A **Save** button appears while anything is marked; it applies the undos (deleting both transactions of a cover or sweep from the ledger, including ones to or from savings accounts). Closing the view discards them.

### Adjustment icons

Category rows show a small icon for each kind of adjustment in the current period, instead of text tags.

The icon shows which way the money moved, and the colour shows what kind of money it was: **green** for excess money, **red** for overspending.

| Icon | Colour | Meaning |
|---|---|---|
| Cover (arrow in) | Red | Covered by another category or a savings account |
| Sweep (arrow out) | Red | Covering another category's overspend |
| Cover (arrow in) | Green | Received a sweep from another category |
| Sweep (arrow out) | Green | Swept to another category or a savings account |
| Rolled in (hooked arrow in) | Green | Positive balance rolled in from an earlier period |
| Rolled in (hooked arrow in) | Red | Overspending rolled in from an earlier period |
| Roll forward (circular arrow) | Green | This period's positive balance was rolled forward |
| Roll forward (circular arrow) | Red | This period's overspending was rolled forward |

Hover an icon (desktop) to see the amounts and the other categories or accounts involved, or open the category's details for the full breakdown.

### Action buttons

On desktop, action buttons appear on the right of each row; on mobile they're in the category's details view. **Cover** (red) appears when the category is overspent, **Sweep** (green) when it has money left over and hasn't been rolled forward this period, and **Roll Forward** (blue, always rightmost) whenever the balance isn't zero, even if it has already been rolled forward this period.

## Roll Forward

When a category has a non-zero balance at the end of a period, you can carry that balance into the next period using **Roll Forward**. Positive balances are added to the next period; intentional overspending is carried as a deduction from the next period. On desktop, click the **Roll Forward** button on the row. On mobile, tap the category to open its details and tap **Roll Forward**.

The roll forward modal lets you enter a partial amount — you don't have to roll the entire balance. The rolled amount is added to (or, for overspending, deducted from) the category's next period — the next week for weekly categories, the next month for monthly, and so on.

You can roll forward more than once in the same period. If the balance changes after a roll forward (for example, more spending lands on an annual category), roll forward again and the new amount is added to the period's existing rollover. The breakdown shows a single *Rolled forward* line with the combined total.

To undo a roll forward, open the category's details and click **×** next to *Rolled forward* (or next to *Rolled in from …* in the receiving period), then **Save**. Undo removes the combined total if you rolled forward more than once.

## Budget History

When you change a category's budgeted amount or period, the change takes effect from the week you're viewing. Historical weeks retain the amount that was set at the time — so past views are always accurate.

## Category Settings

Click a category to open its details view, which shows the group, period, notes (if any), archived status, the balance breakdown, and the transactions counted in the category's current period (this week for weekly categories, this month for monthly, and so on). Split transactions show only the portion allocated to the category. Click **Edit** to open the editor:

- **Name** — not editable for savings and debt categories (it follows the account name)
- **Group** — the group this category belongs to; change it to move the category to another group of the same kind (spending or income)
- **Ticker** — investment categories only: the ticker symbol for the instrument (e.g. `VAS.AX`, `AAPL`); all transactions in this category automatically use this ticker
- **Budget Amount** — dollars budgeted per period (not shown for income categories)
- **Period** — weekly / fortnightly / monthly / quarterly / annually
- **Notes** — optional memo shown in the details view
- **Archive category** — removes the category from the budget page and from new transaction category choices; its history stays in reports. Use **Show archived** on the Budget page to see archived categories (marked *Archived*). Not available for savings and debt categories
- **Catch Up** — see below
- **Delete** — not available for savings and debt categories

## Reordering

On desktop, drag the handle on the left of any group or category row to reorder it. Order is saved to the server immediately.

## Weekly Equivalent

Each category shows a **Weekly** column. For non-weekly categories, this is a proportional estimate of the weekly cost — used for planning purposes only. It has no effect on balance or overspend calculations.

| Period | Weekly Equivalent |
|--------|-----------------|
| Weekly | Budgeted amount |
| Fortnightly | ⌈Budgeted ÷ 2⌉ |
| Monthly | ⌈Budgeted × 12 ÷ 52⌉ |
| Quarterly | ⌈Budgeted × 4 ÷ 52⌉ |
| Annually | ⌈Budgeted ÷ 52⌉ |

Fractional cents are always rounded up.

### Catch-up

Fortnightly, monthly, quarterly and annual spending categories have an optional **Catch Up** toggle, shown in the editor when you're part way through the category's period. When enabled, the weekly equivalent is recalculated from the most recent budget change to the end of the current period:

```
Weekly equivalent = ⌈Budgeted amount ÷ weeks remaining from last budget change⌉
```

**Example:** Partway through a month, with three weeks left, you increase a category's budget from $200 to $300. With catch-up off, the weekly equivalent stays at the standard $300 × 12 ÷ 52 = ~$69.24. With catch-up on, it divides $300 across the remaining 3 weeks of the month, giving $100/week — reflecting how much you actually need to set aside each remaining week.

Catch-up only affects the **Weekly** column. It has no effect on the **Balance** or **Spent** columns, which always use the full budgeted amount over the category's own period.

The catch-up toggle resets automatically when a new period starts — it only applies to the period in which it was enabled.

> **Tip:** Catch-up is most useful for long-period categories (monthly, quarterly, annual) when you adjust the budget partway through a period and want the weekly planning figure to stay accurate.

## Mobile

On mobile, the Budget page is optimised for smaller screens:

- A **floating action button (FAB)** in the bottom-right corner expands to reveal speed dial options: **Add Group**, **Add Income Group**, and **Add Category** (the group picker lists spending and income groups separately)
- **Week navigation** is anchored in a fixed bar above the bottom nav — tap the week label (e.g. "Week 15") to jump back to the current week; the current week is highlighted in green
- **Swipe left or right** on the budget page to navigate between weeks
- Expense groups show **Spent** and **Balance**; the **Budgeted** and **Weekly** columns are hidden. The **Outstanding** column (debt groups) is also hidden, to maximise space for category names
- Adjustment icons are shown on every device; tap a category to see its details, breakdown and undo options
- **Long-press** a group row to open the group editor; a quick tap collapses or expands the group
- Category actions (Cover, Sweep, Roll Forward) are in the category's details view — tap a category to open it
