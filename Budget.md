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
| Weekly | Every Sunday |
| Fortnightly | Every two weeks |
| Monthly | 1st of each month |
| Quarterly | Every three months |
| Annually | Once per year |

The budget view always shows the current week, but each category's **Spent** and **Balance** reflect its own period — not just the current week.

For example, a monthly "Groceries" category set to $600 shows cumulative spending for the entire calendar month, even when you're viewing an earlier or later week within that month.

## Columns

| Column | Description |
|--------|-------------|
| **Category** | The category name, with its period shown as a badge |
| **Budgeted** | The amount set for this category's period |
| **Spent** | Transactions assigned to this category within the current period |
| **Balance** | `Budgeted - Spent + Covers` |

## Groups

Categories are organised into groups (e.g. "Living Expenses", "Savings Goals", "Income"). Groups can be:

- Created, renamed, and deleted
- Reordered by dragging on desktop
- Marked as **Income** groups — income categories are shown separately and factor into the unallocated income footer calculation

## Covers

When a category goes overspent (balance < 0), you can cover it from another category using a **cover transfer**. Click the red balance to open the Cover modal.

A cover moves money from a savings or surplus category to zero out the overspend. The cover is tagged to the specific week so that historical budget views remain accurate.

A category can be covered multiple times — each cover zeroes the current overspend at the time.

**Balance formula:**
```
Balance = Budgeted - Spent + Covers
```

## Budget History

When you change a category's budgeted amount, the change takes effect from the current week. Historical weeks retain the amount that was set at the time — so past views are always accurate.

## Category Settings

Click a category name to open its edit modal:

- **Name**
- **Amount** — dollars budgeted per period
- **Period** — weekly / fortnightly / monthly / quarterly / annually
- **Notes** — optional memo shown in the modal
- **Archive** — hides the category from the budget view (transactions are retained)

## Reordering

On desktop, drag the handle on the left of any group or category row to reorder it. Order is saved to the server immediately.

## Weekly Equivalent (Footer)

The budget footer shows totals. For non-weekly categories, a **weekly equivalent** is calculated for comparison purposes only — it does not affect balance calculations:

| Period | Weekly Equivalent |
|--------|-----------------|
| Fortnightly | Amount ÷ 2 |
| Monthly | Amount × 12 ÷ 52 |
| Quarterly | Amount × 4 ÷ 52 |
| Annually | Amount ÷ 52 |
