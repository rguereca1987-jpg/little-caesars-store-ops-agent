---
name: get-managing-report-product-mix
description: >-
  Use when you need product mix (item qty/sales) from LCE Gateway's daily
  Managing Report. Always Include combos unless the user asks to exclude.
---
# Get Managing Report product mix

Pull product mix (item quantities and sales) from Little Caesars LCE Gateway daily Managing Report.

## Assumptions
- A signed-in browser session for LCE Gateway (franchise `{FRANCHISE_ID}` / user `{GATEWAY_USERNAME}`; use the store the owner names). Do not embed passwords; if logged out, ask the owner to sign in with the browser tool, then continue.
- Read-only: do not change store settings beyond report date/filters needed for the ask.
- **Combos default is Include.** Always count combo/bundle lines in product mix totals unless the owner explicitly asks to exclude combos.

## Inputs
- `{date}` (optional): report date. If omitted, use the date already selected or today.
- `{store}` (optional): franchise store (default `{FRANCHISE_ID}` / `{STORE_FILTER_CODE}`).
- `{combos}` (optional): `include` (**default**) or `exclude` (only when the owner asks to exclude combos).

## Steps
1. Open `{GATEWAY_URL}/Dashboard/Index` (or go straight to Reporting if already on Gateway).
2. Click the **Reporting** icon (bar chart) in the top header → `{GATEWAY_URL}/Reporting/EmbedReport`
3. In **MY REPORTS** → **CV MANAGING REPORTS**, click **MANAGING REPORT**.
4. Set **Franchise Store** if needed, set **Date** to `{date}`, **Hour** = All, **Channel** = All.
5. Click the **Product Mix** tab (pizza-slice icon in the report tab row; tooltip reads "Product Mix").
6. Set the **Combos** toggle to **Include** (default). Use Exclude only if `{combos}` is `exclude`.
7. Optionally sort by **Net Sales** (click column header) descending.
8. Read the table columns: Name, Quantity, Net Sales, Percent Net Sales, Transactions, Percent Transactions, plus the Total row. Include combo-attached item quantities in any item totals you report.

## Report back
- Date, store, Combos **Include** (or Exclude if requested)
- Top items by Net Sales (and/or any items the owner asked for, e.g. stuffed crust)
- Total Net Sales and Total Transactions
- Screenshot of Product Mix if helpful

## Do not
- Default to Combos Exclude
- Transmit orders or edit operational data
- Store passwords
