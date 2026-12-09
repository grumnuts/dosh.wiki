# Reports

Reports are split across two tabs: **Portfolio** (shown first) and **Cashflow**. Each report is a collapsible section, and Dosh remembers which ones you've collapsed.

- **Cashflow** reports cover one calendar year — choose it with the year dropdown at the top (shown on the Cashflow tab).
- **Portfolio** charts cover your full history. Use the timeline control above a chart to switch between **Month**, **Year**, **3 Year**, **5 Year** and **All**, and the **‹ ›** arrows to step back and forward.

---

## Portfolio Tab

### Net Worth

Plots the combined balance of all open accounts plus the market value of your investment holdings, month by month. Summary cards show your current **Net Worth**, **Assets** and **Liabilities**. A negative net worth indicates total liabilities exceed total assets. The line turns red when net worth is negative or trending down month-over-month.

### Portfolio Breakdown

Shows each asset as a percentage of total assets (**% of Assets**). Investment holdings are listed individually by ticker.

Assets are listed by their share of the portfolio, highest first. Percentages are distributed using the largest-remainder method so they always sum to exactly 100%.

**Excluding assets** — hover a row to reveal an **Exclude** button. Clicking it removes that asset from the breakdown and recalculates percentages across the remaining assets. Exclusions are saved in your browser and persist across sessions.

To review or restore excluded assets, click the **N excluded assets — show** link at the bottom of the table. Each excluded row shows a **Re-add** button to restore it. Click **Hide excluded** to collapse the list again.

### Account Balances

Shows each account's balance over time as a line chart. Click any row in the table below the chart to isolate that account — the chart zooms to fit only that account's range, making it easy to see changes in smaller accounts that would otherwise be flattened by larger ones (like a superannuation account). Click the row again or tap **Show all** to return to the full view.

Closed accounts are hidden from Account Balances. Their historical transactions still appear in Cashflow reports, but closed accounts are removed from status/progress views.

### Goals

Shows savings goals and debt payoff progress. Accounts are grouped into two sections:

**Savings** — all savings accounts with a goal amount set. Each card shows:
- Balance history as a solid line and a projected trend as a dashed line
- A progress bar toward the goal amount
- **On track** / **Off track** status and the weekly amount needed if a goal target date is set, or a projected completion month if no target date is set

**Debts** — all active debt accounts. Each card shows:
- Balance history and a projected payoff trend
- A progress bar showing how much of the debt has been paid off
- Projected paid-off date based on recent monthly payment trends

Closed debt accounts are hidden from Goals once they are paid off and closed.

The projection uses the average monthly change over the last 3 months and extends up to 20 years.

### Investments

Shows the current state of your investment portfolio across all accounts, and how its value has changed over time. Only visible when investment holdings exist.

**Holdings table** — one row per ticker:

| Column | Description |
|--------|-------------|
| **Ticker** | The ticker symbol and instrument name |
| **Units** | Total quantity held across all accounts |
| **Avg Cost** | Cost basis per unit. Cost basis is trade value plus buy fees for the current holdings, reduced proportionally after sells |
| **Price** | Last fetched market price |
| **Value** | Units × Price |
| **Gain / Loss** | Value − cost basis, shown as a dollar amount and percentage |

A **Total** row sums the portfolio. On mobile, Units, Avg Cost and Gain / Loss columns are hidden, with gain/loss shown under the ticker instead.

Prices are fetched from Yahoo Finance when the report opens and hourly in the background. Click **Refresh** to fetch the latest prices; the time of the last update is shown alongside it.

**Portfolio Value Over Time** — a chart of your portfolio's market value over time, based on price snapshots. Click a holding in the table to focus the chart on that ticker; click it again to return to the whole portfolio. The Y-axis uses full dollar labels for smaller ranges and compact `$k` / `$M` labels only for larger values.

#### Setting up investment tracking

1. Add or open a category in an investment group
2. Enter the **Ticker** for the instrument (e.g. `VAS.AX`, `AAPL`)
3. When recording a transaction against that category, fill in **Quantity**, **Trade value**, and **Fee**
4. The transaction amount is the actual account cash movement, including fees

Holdings are recalculated from transactions each time an investment transaction is saved. Prices are fetched automatically when a new ticker is first seen, and can be refreshed manually at any time.

---

## Cashflow Tab

### Spending by Category

A bar chart of monthly spending, followed by a breakdown of spending by category across all months of the year:

- Rows = budget categories
- Columns = months (Jan–Dec), then **Total**
- Each cell = total spent in that category for that month (refunds are netted off; split transactions count towards each split's category)
- **Avg/wk** = the category's spending divided by the actual weeks covered (days ÷ 7), up to today for the current year or 31 December for past years
  - In the year your budget started, the average counts from the first month in full swing: the first month with spending in at least half as many categories as your busiest month. Earlier months, such as a few transactions entered retrospectively, are left out of the average but still shown in the monthly columns. Years before that show **—**
  - Later years use the full year
  - Hover over the **Avg/wk** header to see which month the average starts from

On mobile, pick a month to see that month's amount per category alongside Avg/wk.

Use this to spot categories where spending is trending up or identify months with unusually high costs.

### Overspend

Shows a summary of every category where your spending **exceeded** your budget at any point during the year. Each category appears as a single row with its **Group** and annual totals:

- **Annual Budget** — the category's budget amount × number of periods in a year
- **Spent** — total amount spent across all periods in the year (credits and refunds are netted against spending)
- **Over** — total accumulated overspend across all periods

Overspend is calculated per period (week, fortnight, month, etc.) using the budget amount in effect at the time, and summed — so a category that overspent in two separate months shows the combined overspend from both periods.

Useful for reviewing where your budget needs adjusting.

### Income by Category

A stacked bar chart showing monthly income broken down by income group, followed by a full category breakdown table. On desktop the table shows all 12 months at once; on mobile, use the month selector to view one month at a time.

Helps you understand the composition of your income — useful if you have multiple income sources or variable freelance/side income.

### In vs Out

A monthly breakdown of all money flowing in and out of your accounts. Displayed as a bar chart and a table with **In**, **Out**, **Net** and **Savings Rate** (net as a percentage of money in) for each month. Helps you see at a glance which months you ran a surplus and which you ran a deficit.

**In** is the sum of all positive transactions (income, transfer inflows, cover inflows, sweeps received). **Out** is the sum of all negative transactions (expenses, transfer outflows, cover outflows, sweeps sent). Starting balance and reconciliation adjustments are excluded as they are accounting artefacts, not real cash flows.

At the all-accounts level, transfers cancel out (every outflow has a matching inflow), so the Net is unaffected. On a per-account view, transfers are visible as real money moving through that account.

Use the account list on the left to filter In vs Out to a specific account. "All accounts" is selected by default.

### Payees

Lists every payee you've transacted with during the year, alphabetically, with a search box to filter the list. Select a payee to see a monthly bar chart of income and expenses with that payee, and a table with each month's **Income**, **Expense** and **Net**.
