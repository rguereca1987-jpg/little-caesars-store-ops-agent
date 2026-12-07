---
name: check-cashier-performance
description: >-
  Use when checking cashier performance (ticket avg, over-short, cash pulls) on
  LCE Gateway.
---
# Check Cashier Performance report

Pull the Cashier Performance report from Little Caesars LCE Gateway (CV Operations).

## Assumptions
- A signed-in browser session for LCE Gateway (user `{GATEWAY_USERNAME}` / store `{FRANCHISE_ID}`). Do not embed passwords; if logged out, ask the owner to sign in with the browser tool, then continue.
- Read-only: only change report parameters (dates/store) as requested; do not edit operational data.

## Inputs
- `{start_date}` — report Start Date (e.g. MM/DD/YYYY)
- `{end_date}` — report End Date (e.g. MM/DD/YYYY)
- `{store}` (optional) — franchise store checkbox/code (default `{STORE_FILTER_CODE}` / `{FRANCHISE_ID}`)

If the owner says "last week" or similar, resolve to concrete start/end dates in `{TIMEZONE}` before running.

## Steps
1. Open `{GATEWAY_URL}/Reporting/EmbedReport` (via Dashboard → Reporting bar-chart icon if needed).
2. In **MY REPORTS** sidebar under **CV OPERATIONS**, click **CASHIER PERFORMANCE**.
   - Report link shape: `{GATEWAY_URL}/Reporting/Report?Type=report&ReportName=%7BCV Operations%7D Cashier Performance`
3. Wait for the parameter pane (Start Date, End Date, Franchise Store, Report Language).
4. Set **Start Date** to `{start_date}` and **End Date** to `{end_date}` (calendar pickers).
5. Under **Franchise Store**, ensure `{store}` (`{STORE_FILTER_CODE}`) is checked.
6. Click green **View report**.
7. Wait for the table to load. Read columns: Name, Customer Count, Ticket Average, Avg Cash-Pull, High Cash-Pull, Canceled Tills, Till Count, Total Over-Short, Avg Over-Short.

## Report back
- Date range and store
- Notable cashiers (e.g. high over-short, high ticket average) and key metrics the owner asked for
- Full table summary or screenshot if helpful

## Do not
- Change other people's data or submit operational changes
- Store passwords
