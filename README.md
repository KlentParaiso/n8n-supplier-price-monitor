# Supplier Price Change Monitor | n8n Automation

An n8n workflow that checks supplier price lists against a master list, records every change, and emails a summary report.

> This is a portfolio project. It uses simulated supplier data and was tested end to end with live Gmail and Google Sheets integrations. It is not presented as a production deployment.

## Project Overview

When a supplier emails a new price list, this workflow picks up the CSV attachment and compares each product with a master price list in Google Sheets. It logs price increases, decreases, and new products to a history sheet, then sends an HTML report that highlights increases above 10%. Master prices are never changed automatically, so a person stays in control of what gets approved.

## Business Problem

Suppliers often send updated price lists as spreadsheets with hundreds or thousands of rows. Checking them by hand creates several problems:

- **Slow comparison:** each product has to be matched and checked against the current price.
- **Missed cost increases:** a small number of important changes can be buried among many unchanged rows.
- **Margin risk:** if a cost increase goes unnoticed, selling prices may not be reviewed in time.
- **No reliable history:** without a consistent log, it is hard to see how a supplier's prices have changed.

## Solution

The workflow turns each supplier email into a structured comparison:

1. It checks Gmail every 15 minutes for price list emails from the supplier.
2. It extracts the CSV attachment and matches products to the master list by SKU.
3. It classifies each product as increased, decreased, unchanged, new, or needing review.
4. It saves increases, decreases, and new products to a price history sheet.
5. It emails a summary with the key counts, the largest increases, and any data issues.

## Workflow Architecture

The workflow has 8 nodes. After the comparison step it splits into two branches: one records the history, and the other sends the report.

```mermaid
flowchart LR
    A["Gmail Trigger"] --> B["Extract from File"]
    B --> C["Read Master Prices"]
    C --> D["Compare Prices"]
    D --> E["Filter Changed and New Products"]
    E --> F["Append Price History"]
    D --> G["Build Email Summary"]
    G --> H["Send Price Report"]
```

| Node | Purpose |
|---|---|
| Gmail Trigger | Finds supplier emails with a CSV attachment |
| Extract from File | Converts the CSV into rows |
| Read Master Prices | Loads current prices from Google Sheets |
| Compare Prices | Matches SKUs, calculates changes, and checks data quality |
| Filter Changed and New Products | Keeps only increased, decreased, and new products |
| Append Price History | Adds records to the history sheet, or updates them if they already exist |
| Build Email Summary | Creates the HTML report |
| Send Price Report | Sends the report through Gmail |

## Key Features

- **Automated Gmail monitoring** every 15 minutes
- **CSV attachment extraction**, ignoring other attachments such as logos
- **SKU-based product matching** between the supplier file and the master list
- **Integer-based price calculations** in whole cents, which avoids decimal rounding errors
- **Price change detection** for increases, decreases, and new products
- **Configurable price increase threshold**, set to flag increases above 10%
- **Data quality validation** for blank SKUs, duplicate SKUs, and invalid prices
- **Historical price tracking** in Google Sheets
- **Duplicate record prevention** using the Gmail message ID and SKU
- **Automated HTML email reporting**, sent even when no prices have changed
- **Top 10 price increase reporting**, sorted by percentage

## Technology Stack

| Technology | Purpose |
|---|---|
| Self-hosted n8n | Runs and schedules the workflow |
| JavaScript | Compares prices, validates data, and builds the report |
| Gmail API | Receives supplier emails and sends the report |
| Google Sheets API | Reads master prices and stores price history |
| Google Drive API | Lets n8n find and list the spreadsheet |
| OAuth 2.0 | Authorizes n8n to access the Google account without storing a password |
| CSV | Format of the supplier price list |

## Test Results

Results from testing with the sample files in [`data/`](data/):

| Measure | Result |
|---|---:|
| Master products | 1,000 |
| Supplier products processed | 1,020 |
| Price increases | 150 |
| Price decreases | 100 |
| Unchanged products | 750 |
| New products | 20 |
| Price increases above 10% | 30 |
| Price history records | 270 |
| Workflow nodes | 8 |

**Duplicate check:** the same email was processed twice during manual testing. Based on the observed spreadsheet results, the history remained at 270 records.

## Business Value

- **Less repetitive work:** routine matching and comparison no longer has to be done by hand.
- **Better pricing visibility:** each report shows what changed and by how much.
- **Support for purchasing decisions:** price history gives buyers a reference when reviewing or negotiating with a supplier.
- **Earlier view of margin risks:** larger cost increases are flagged so selling prices can be reviewed.

## Screenshots

**n8n workflow**

![n8n workflow with 8 nodes, splitting into a price history branch and an email report branch](screenshots/workflow.png)

**Email report**

![Email report with summary counts and the top 10 price increases](screenshots/email-report.png)

**Price history** (the `record_id` column is hidden in this view)

![Price history sheet showing old and new prices, percentage change, status, and flag](screenshots/price-history.png)

**Master price list**

![Master price list sheet with SKU, product name, and price](screenshots/master-price-list.png)

## Setup Instructions

**You will need:** a self-hosted n8n instance (tested on version 2.50.20), a Gmail account, and a Google Cloud project.

1. **Create the spreadsheet.** Add two tabs named exactly `Master` and `Price_History`. Import [`master_price_list.csv`](data/master_price_list.csv) into the first and [`price_history.csv`](data/price_history.csv) into the second. Format the `sku` columns as plain text.
2. **Set up Google access.** In Google Cloud, enable the Gmail, Google Sheets, and Google Drive APIs, then create an OAuth client using the redirect URL shown in n8n.
3. **Import the workflow.** In n8n, import [`supplier-price-monitor.json`](workflow/supplier-price-monitor.json).
4. **Select credentials.** Choose your Gmail credential in `Gmail Trigger` and `Send Price Report`, and your Google Sheets credential in `Read Master Prices` and `Append Price History`.
5. **Replace the placeholders:**

   | Node | Replace |
   |---|---|
   | Gmail Trigger | `SUPPLIER_EMAIL@example.com` in both the Search and Sender filters |
   | Read Master Prices, Append Price History | `YOUR_SPREADSHEET_ID` |
   | Build Email Summary | The `HISTORY_URL` value, using the full URL of your `Price_History` tab |
   | Send Price Report | `YOUR_EMAIL@example.com` |

6. **Test it.** Email [`supplier_price_list.csv`](data/supplier_price_list.csv) from the supplier address with "price list" in the subject. Run the workflow manually, compare the output with the results above, then activate it.

To change the threshold, edit `FLAG_ABOVE_PERCENT` in `Compare Prices` and update the "above 10%" label in `Build Email Summary`.

## Limitations

- The workflow is configured for a single supplier.
- The CSV must contain the columns `sku`, `product_name`, and `price`.
- Master prices must be reviewed and updated manually.
- Duplicate prevention applies to the same Gmail message and SKU combination.
- Identical files sent in separate emails are treated as separate submissions.
- Running the workflow again manually can resend the email report.

## Author

**Klent Paraiso**
Data Analyst | Workflow Automation

- Portfolio: [klentparaiso.com](https://klentparaiso.com)
- GitHub: [github.com/KlentParaiso](https://github.com/KlentParaiso)
