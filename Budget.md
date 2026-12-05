# Budget

The Budget page is the heart of Dosh. It shows your current week's budget across all groups and categories, with how much you've spent and what's left.

## Zero-Based Budgeting

Every dollar of income is assigned to a category. The goal is for:

```
Total Income Budgeted = Total Expenses Budgeted
```

The footer row shows **Unallocated income** — the difference between budgeted income and budgeted expenses for the week. Aim to get this to zero.

## Budget Periods

Each category has its own period, independent of the weekly budget view:

| Period | Resets |
|--------|--------|
| Weekly | Every Sunday (or Monday, depending on your week start setting) |
| Fortnightly | Every two weeks |
| Monthly | 1st of each month |
| Quarterly | Every three months (Jan, Apr, Jul, Oct) |
| Annually | 1st of January |

The budget view always shows the current week, but each category's **Spent** and **Balance** reflect its own period — not just the current week.

For example, a monthly "Groceries" category set to $600 shows cumulative spending for the entire calendar month, even when you're viewing an earlier or later week within that month.

## Columns

| Column | Description |
|--------|-------------|
| **Category** | The category name, with its period shown as a badge |
| **Budgeted** | The amount set for this category's period |
| **Weekly** | Weekly equivalent amount (see below) |
| **Spent** | Transactions assigned to this category within the current period |
| **Balance** | `Budgeted - Spent + Covers` |

## Groups

Categories are organised into groups (e.g. "Living Expenses", "Savings Goals", "Income"). Groups can be:

- Created, renamed, and deleted
- Reordered by dragging on desktop
- Collapsed and expanded by clicking the group row — a chevron to the left of the group name indicates the current state
- Marked as **Income** groups — income categories are shown separately and factor into the unallocated income footer calculation

To **edit** a group on desktop, use the edit button that appears on the right of the group row on hover. On **mobile**, long-press the group row (hold for 1 second) to open the group editor.

### Debt Payments

The **Debt Payments** section is a special group created and managed automatically. When you create a Debt account, a matching category appears here. These categories cannot be renamed or deleted from the Budget page — they are controlled by their corresponding account. See [Debt Budget Categories](Accounts#debt-budget-categories) for details.

When a debt account is closed, its matching Debt Payments category is hidden from the Budget page. Reopening the debt account restores the category.

### Savings & Investments

The **Savings & Investments** section appears at the bottom of the budget page. It consolidates savings accounts and investment categories into a single view:

- **Savings accounts** — each savings account appears as a row showing its current balance and any budgeted contribution for the period
- **Investment categories** — categories in an investment group (with a ticker) appear here, showing budgeted contribution, amount spent (i.e. invested), and remaining balance

This section is read-only; to edit a category, click it to open its details, then click **Edit**.

## Covers

When a category goes overspent (balance < 0), you can cover it from a savings account or another category's leftover balance using a **cover transfer**. Click the red **Cover** button on the row. On mobile, tap the category to open its details and tap **Cover**.

A cover moves money from a savings account to zero out the overspend. The cover is tagged to the specific week so that historical budget views remain accurate.

The cover modal defaults to the first available savings account and the full overspent amount. You can enter a **partial amount** — useful when covering from multiple sources or accounts across separate transactions — or choose another account/category source. A category can be covered multiple times; each cover reduces the current overspend by the chosen amount.

## Sweep to Savings

When a category has a positive balance (unspent budget), you can sweep the surplus to a savings account. On desktop, hover over a category row and click the **Sweep** button. On mobile, tap the category row to open the editor and tap **Sweep**.

The sweep modal lets you:
- Enter the amount to sweep (defaults to the full available balance)
- Choose which spending account to transfer from
- Choose which savings account to receive the funds

The sweep reduces the category balance by the swept amount, and both transactions appear in the transaction list for matching when you import your next CSV.

**Balance formula:**
```
Balance = Budgeted - Spent + Covers - Sweeps + Rolled in - Rolled out
```

Covers are net of any covers the category has given to other categories, and Sweeps are net of any sweeps the category has received. Rolled in and Rolled out are signed: rolled-forward overspending is negative, so it reduces the next period's balance and brings the source period back to zero.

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

Possible lines are **Covered by …**, **Covering …**, **Swept to …**, **Swept from …**, **Rolled in from wk of …** and **Rolled forward**. In the details view, every one of these lines has a **×**. Clicking it marks the line for undo: it's struck through and the balance shows the result. Click **↺** to keep it. A **Save** button appears while anything is marked; it applies the undos (deleting both transactions of a cover or sweep from the ledger, including ones to or from savings accounts). Closing the view discards them.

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

On desktop, action buttons appear on the right of each row; on mobile they're in the category's details view. **Cover** (red) appears when the category is overspent, **Sweep** (green) when it has money left over, and **Roll Forward** (blue, always rightmost) whenever the balance isn't zero, even if it has already been rolled forward this period.

## Roll Forward

When a category has a non-zero balance at the end of a period, you can carry that balance into the next period using **Roll Forward**. Positive balances are added to the next period; intentional overspending is carried as a deduction from the next period. On desktop, click the **Roll Forward** button on the row. On mobile, tap the category to open its details and tap **Roll Forward**.

The roll forward modal lets you enter a partial amount — you don't have to roll the entire balance. The rolled amount appears as a credit in the next period, effectively giving that category a head start.

You can roll forward more than once in the same period. If the balance changes after a roll forward (for example, more spending lands on an annual category), roll forward again and the new amount is added to the period's existing rollover. The breakdown shows a single *Rolled forward* line with the combined total.

To undo a roll forward, open the category's details and click **×** next to *Rolled forward* (or next to *Rolled in from …* in the receiving period), then **Save**. Undo removes the combined total if you rolled forward more than once.

## Budget History

When you change a category's budgeted amount, the change takes effect from the current week. Historical weeks retain the amount that was set at the time — so past views are always accurate.

## Category Settings

Click a category to open its details view, which shows the group, period, notes (if any), archived status, the balance breakdown, and the transactions counted in the category's current period (this week for weekly categories, this month for monthly, and so on). Split transactions show only the portion allocated to the category. Click **Edit** to open the editor:

- **Name**
- **Amount** — dollars budgeted per period
- **Period** — weekly / fortnightly / monthly / quarterly / annually
- **Group** — the group this category belongs to; can be changed to move the category to a different group
- **Notes** — optional memo shown in the modal
- **Catch up** — see below
- **Ticker** — for investment categories: the ticker symbol for the instrument (e.g. `VAS.AX`, `AAPL`); all transactions in this category automatically use this ticker
- **Archive category** — removes the category from the budget page and from new transaction category choices; its history stays in reports. Use **Show archived** on the Budget page to see archived categories (marked *Archived*)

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

Each category has an optional **Catch up** toggle. When enabled, the weekly equivalent is recalculated dynamically from the most recent budget change to the end of the current period:

```
Weekly equivalent = ⌈Budgeted amount ÷ weeks remaining from last budget change⌉
```

**Example:** It's week 3 of a monthly period and you increase a category's budget from $200 to $300. With catch-up off, the weekly equivalent stays at the standard $300 × 12 ÷ 52 = ~$69. With catch-up on, it divides $300 across the remaining 2 weeks of the month, giving $150/week — reflecting how much you actually need to set aside each remaining week.

Catch-up only affects the **Weekly** column. It has no effect on the **Balance** or **Spent** columns, which always use the full budgeted amount over the category's own period.

The catch-up toggle resets automatically when a new period starts — it only applies to the period in which it was enabled.

> **Tip:** Catch-up is most useful for long-period categories (monthly, quarterly, annual) when you adjust the budget partway through a period and want the weekly planning figure to stay accurate.

## Mobile

On mobile, the Budget page is optimised for smaller screens:

- A **floating action button (FAB)** in the bottom-right corner expands to reveal speed dial options for adding a group, an income group, or a category (the group picker lists spending and income groups separately)
- **Week navigation** is anchored in a fixed bar above the bottom nav — tap the week label (e.g. "Week 15") to jump back to the current week; the current week is highlighted in green
- **Swipe left or right** on the budget page to navigate between weeks
- Expense groups show **Spent** and **Balance**; the **Weekly** column is hidden. The **Outstanding** column (debt groups) is also hidden, to maximise space for category names
- Adjustment icons are shown on every device; tap a category to see its details, breakdown and undo options
- **Long-press** a group row (hold for 1 second) to open the group editor; a quick tap collapses or expands the group
- Category actions (Cover, Sweep, Roll Forward) are in the category's details view — tap a category to open it
