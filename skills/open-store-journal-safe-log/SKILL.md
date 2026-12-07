---
name: open-store-journal-safe-log
description: >-
  Use when opening Little Caesars Store Journal Safe Log (change fund) from LCE
  Gateway, or reading/updating Safe Log cash counts.
---
# Open Store Journal Safe Log

Pull up the Little Caesars Store Journal **Safe Log** (change fund breakdown) from LCE Gateway in a signed-in browser session.

## Assumptions
- The browser is signed in to LCE Gateway as the target store user (store `{STORE_NUMBER}` = `{GATEWAY_USERNAME}`). Header should show `Hello, {store_user}`.
- Read-only by default. Do not click **Save** unless the owner asked to enter or change Safe Log values and confirmed the numbers.
- Do not store or type passwords. If logged out, ask the owner to sign in with the browser tool, then continue.

## Inputs
- `{store}` (optional): which store session to use. Default is whatever Gateway session is already signed in. If the wrong store is signed in, log out and sign in as that store first (clear autofill; type the username once, never the password).
- `{mode}` (optional): `view` (default) or `edit`. Only use `edit` when the owner supplied coin/bill/drawer amounts to enter.

## Steps
1. Open `{GATEWAY_URL}/Dashboard/Index` (or log in if the Login page appears).
2. Confirm the header shows the intended store (`Hello, {store_user}`).
3. Under **MY HELPFUL LINKS**, click **Store Journal** (notebook icon). SSO goes through `GatewaySSO/SignOn?appName=Store Journal` and lands on the Store Journal home (StoreDiario).
4. On the Store Journal home, under **Apps**, click the yellow **Safe Log** button.
5. Wait for the Safe Log page (**Store Journal Safe Log - Change Fund Breakdown**).
6. Scroll the change fund table. Time columns include **Open** and later periods. Read coins, bills, cash drawers, and totals as shown.
7. If `{mode}` is `view`: stop. Report the visible Open (and other filled) column amounts. Do not edit cells. Do not Save.
8. If `{mode}` is `edit` and the owner gave amounts: enter only the requested cells, then **confirm with the owner** before clicking **Save**. Never click Save without that confirmation. **Discard Changes** cancels edits.

## Report back
- Store user confirmed in Gateway header
- That Safe Log loaded
- Open-column (and any other filled columns) coin, bill, drawer, and grand totals
- Whether anything was saved (default: no)

## Do not
- Hardcode demo cash amounts from a teach recording
- Save Safe Log without an explicit owner confirmation of the numbers
- Open Store Journal while signed into the wrong store
- Embed credentials or SSO tokens in notes
