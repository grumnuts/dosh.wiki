# CSV Import

Dosh can import transactions from a CSV file exported from your bank. The import wizard walks you through mapping columns, reviewing detected duplicates, and confirming the import.

## Starting an Import

1. Go to **Ledger** and click the import (upload) icon in the Transactions header. On mobile, tap the **+** button and choose **Import Transactions**.
2. Click to select your CSV file
3. Choose the account to **Import into**
4. Choose the **Date format** used in the file
5. Untick **File has a header row** if the first row is data rather than column names
6. Click **Next: Map Columns**

## Column Mapping

Dosh does not assume a fixed CSV format. Map your CSV's columns to Dosh's fields — each dropdown shows the column names (or *Column 1*, *Column 2*… without a header row) with a sample value:

| Field | Required | Description |
|-------|----------|-------------|
| **Date** | Yes | Transaction date |
| **Payee** | No | Who the transaction is with |
| **Description** | No | Additional description or reference |
| **Amount (single column)** | One of these | Signed amount — negative for money out, positive for money in |
| **Debit column** / **Credit column** | One of these | For banks that use separate columns: debits are imported as money out, credits as money in |

Supported date formats:
- `DD/MM/YYYY`
- `MM/DD/YYYY`
- `YYYY-MM-DD`

Two-digit years (e.g. `25`) are read as 20xx. Rows whose date can't be read are skipped. Click **Preview** when the columns are mapped.

## Duplicate Detection

Before confirming, Dosh checks each row against existing transactions in the same account. A row is flagged as a duplicate when the account already has a transaction with the **same date and amount**. When the row has a payee, Dosh first looks for a transaction that also has the same payee (case-insensitive), then falls back to date and amount.

Flagged duplicates are pre-skipped in the preview. You can:
- **Leave unticked** — skip importing this row
- **Tick** — import it anyway if the duplicate flag is a false positive (e.g. two genuine same-day purchases for the same amount)

Use **Select all** or **Skip all** to change every row at once.

To find duplicates that are already in the ledger, use the **Possible duplicates** filter on the transaction list — see [Transactions](Transactions#filtering--search).

## Rules Applied Automatically

When you confirm the import, the [Rules Engine](Rules-Engine) is applied to each imported transaction. Rules can automatically set the payee, category, description or other fields, or convert the transaction to a transfer, based on conditions you've configured.

This means if you've set up a rule like "any transaction with payee containing 'Woolworths' → set category to Groceries", it will be applied automatically during import.

## Reviewing & Confirming

The preview table shows each row's date, payee, amount and duplicate status, with a count of how many rows will be imported. Untick rows you don't want to import, then click **Import N transactions** to save.

After import, transactions are immediately visible in the ledger and the budget totals update accordingly. Anything a rule didn't categorise shows up in the **Uncategorised** count.

## Tips

- Export your CSV from your bank's online portal — look for "Download transactions" or "Export to CSV"
- Import the same file multiple times safely — duplicates will be flagged and can be skipped
- Set up [Rules](Rules-Engine) before importing to auto-categorise your transactions
