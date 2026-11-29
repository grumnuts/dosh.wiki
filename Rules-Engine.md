# Rules Engine

The Rules Engine automatically sets transaction fields based on conditions you define. Rules run when:

- A transaction is created or edited manually (unless the transaction has **Ignore Rules** enabled)
- Transactions are imported via CSV (unless the transaction has **Ignore Rules** enabled)
- You manually trigger a rule (or all rules) from the Rules page

> **Note:** If a transaction has the **Ignore Rules** toggle enabled, the rules engine skips it entirely — even if conditions match. This can be set per-transaction from the transaction form, or applied to multiple transactions at once via [Bulk Edit](Transactions#bulk-edit).

## Structure

Rules are organised into **Rule Groups** (for your own organisation — e.g. "Groceries", "Bills", "Income"). Within each group, you can have multiple **Rules**.

Each Rule has:
- **Conditions** — criteria that must match for the rule to fire
- **Condition logic** — `AND` (all conditions must match) or `OR` (any condition can match)
- **Actions** — what to set when the rule fires

## Conditions

| Field | Available Operators |
|-------|-------------------|
| Payee | is, is not, contains, starts with, ends with |
| Description | is, is not, contains, starts with, ends with |
| Date | is, is not, contains, starts with, ends with |
| Amount | is, is not |
| Account | is, is not |
| Category | is, is not |

Conditions are case-insensitive for text fields. Amount conditions compare the absolute value (e.g. `23.99` matches both a $23.99 debit and credit).

## Actions

| Field | Description |
|-------|-------------|
| Payee | Set or normalise the payee name |
| Description | Set or override the description |
| Category | Assign the transaction to a budget category |
| Amount | Override the transaction amount |
| Account | Reassign to a different account |
| Date | Override the date |
| Transaction Type | Convert the transaction to a **Transfer** |

Setting **Transaction Type → Transfer** turns a matching transaction into a transfer: its category, splits and investment details are cleared, so it no longer affects any budget category. This is useful for things like credit card repayments or movements between your own accounts that arrive via CSV import.

The most common action is setting the **Category** — this is what makes rules useful for auto-categorisation during import.

Rule actions **always override** existing field values. If a transaction already has a category set, a matching rule will still replace it. To prevent a rule from applying to a specific transaction, use the [Ignore Rules](Transactions#ignore-rules) toggle on that transaction.

## Condition Logic

- **AND** — All conditions must be true for the rule to fire. Use this for precise matching (e.g. payee = "Woolworths" AND amount > $50).
- **OR** — Any condition being true triggers the rule. Use this to consolidate variations (e.g. payee contains "Coles" OR payee contains "Woolworths" → Groceries).

## Creating a Rule

1. Go to **Rules** in the sidebar
2. Create a Rule Group if needed, or select an existing one
3. Click **+ Rule** inside the group
4. Give the rule a name (e.g. "Woolworths → Groceries")
5. Add one or more conditions
6. Choose AND or OR logic
7. Add one or more actions
8. Save

## Running Rules

**On a single rule:** Click the run button next to a rule to apply it to all existing transactions.

**All rules at once:** Click **Run All Rules** to apply every enabled rule to your entire transaction history.

This is useful after adding new rules — run them once to backfill existing transactions.

## Enabling / Disabling

Each rule has an enable/disable toggle. Disabled rules are skipped entirely — they don't run automatically, aren't included in **Run All Rules**, and are ignored when checking for conflicts.

## Rule Order

Rules run in rule group order, then in order within each group. If multiple rules match a transaction, all of them fire — later rules overwrite fields set by earlier ones.

**More specific rules always win.** If one rule can only ever match a subset of what another rule matches, Dosh runs it after the general rule so its actions take priority — regardless of which group it's in or when it was created. For example:

| Rule | Conditions | Action |
|------|-----------|--------|
| Rent | Description contains "Apple" | Category → Rent |
| Apple Music | Description is "Apple" AND Amount is 23.99 | Category → Apple Music |

An "Apple" transaction for $23.99 is categorised as **Apple Music**; any other transaction containing "Apple" is categorised as **Rent**.

## Conflict Detection

When you save a rule, Dosh checks it against your other enabled rules. A conflict is only flagged when all of these are true:

- The two rules could match the same transaction
- They set the **same field to different values** (two rules setting the same category don't conflict)
- **Neither rule is a more specific version of the other** (see [Rule Order](#rule-order))

Text conditions on the same field with unrelated values — e.g. Description contains "Coles" and Description contains "Direct Debit 600993" — are treated as matching different transactions and don't conflict.

Conflicts that are still flagged are genuinely ambiguous, e.g. "Amount is 23.99 → Apple Music" alongside "Description contains Apple → Rent": a transaction for Apple at $23.99 matches both, and neither rule is more specific. You can:

- **Refine** one rule so it's clearly more specific than the other (e.g. add "Description is Apple" to the Apple Music rule)
- **Save anyway** — both rules are kept and the one that runs later wins

The check only runs when a rule's conditions, condition logic or actions change, so renaming a rule, moving it to another group, or toggling it on/off is never blocked.
