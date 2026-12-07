---
name: find-round-pizza-count
description: >-
  Use when you need the round pizza count from LCE Gateway's CV Managing Report
  (store sales/production tally).
---
# Find round pizza count

Pull the current round pizza total from Little Caesars LCE Gateway Managing Report.

## Assumptions
- A signed-in browser session for LCE Gateway (user `{GATEWAY_USERNAME}` / store `{FRANCHISE_ID}`). Do not embed or type passwords; if logged out, ask the owner to sign in with the browser tool, then continue.
- Read-only: never change report settings, never submit orders.

## Inputs
- `{date}` (optional): report date if the owner asks for a day other than the report's default/current view. If omitted, use whatever date the Managing Report opens with.

## Steps
1. Open `{GATEWAY_URL}/Dashboard/Index` (or the Gateway login page if a login screen appears — assume signed in after the owner authenticates).
2. Click the **Reporting** icon (bar chart) in the top header.
3. On `{GATEWAY_URL}/Reporting/EmbedReport`, in the left **MY REPORTS** sidebar under **CV MANAGING REPORTS**, click **MANAGING REPORT**.
   - Direct report link shape (for reference): `{GATEWAY_URL}/Reporting/Report?Type=report&ReportName=%7BCV Managing Reports%7D Managing Report`
4. Wait for the Managing Report to load in the main pane.
5. If `{date}` was provided and the report has a date control, set it to `{date}` and apply/refresh.
6. Click the **Round Pizzas** tab at the top of the report (alongside Net Sales / Transactions).
7. Read the **Total** row under the **Amount** column — that is today's round pizza count. Also note Previous Week, 4 Week Avg, and Scheduled if visible.

## Report back
- Round pizza **Amount** total
- Previous Week / 4 Week Avg / Scheduled if shown
- Which date the report reflects
- Screenshot of the Round Pizzas totals if helpful

## Do not
- Transmit orders, edit build-tos, or change store settings
- Store or repeat passwords
