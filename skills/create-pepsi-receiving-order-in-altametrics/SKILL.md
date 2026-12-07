---
name: create-pepsi-receiving-order-in-altametrics
description: >-
  Use when receiving a Pepsi delivery into Altametrics for the owner's store
  (Food → Daily Transactions → Receiving).
---
# Create Pepsi receiving order in Altametrics

Assumes a signed-in browser session to Altametrics as `{ALTAMETRICS_USERNAME}` for store `{ALTAMETRICS_STORE_ID}`. Never embed credentials. If the session timed out, ask the owner to sign in with the browser tool (and complete any captcha), then continue.

## Inputs
- `{delivery_date}` — Applied Delivery Date for the Pepsi truck (MM/DD/YYYY). Typically the next route delivery date.

## Steps
1. Open Altametrics (`{STORE_NUMBER}` / `{ALTAMETRICS_USERNAME}`). If already on Dashboard, continue.
2. Open the left hamburger menu → **Food** → **Daily Transactions** → **Receiving**.
3. On the Receiving Summary, click the **+ / Add** control in the ribbon.
4. In the **Add** modal, open **Select Vendor** and choose **PEPSI** (not `{BLUE_LINE_VENDOR}` or PREP).
5. Click **Add** in the modal to open the new PEPSI receiving sheet.
6. Open the **Stats** tab if needed to edit header fields.
7. Set **Applied Delivery Date** to `{delivery_date}` using the calendar picker (click the calendar icon, select the day).
8. Confirm with the owner before saving if quantities or invoice details still need entry. The usual happy path saved an empty shell with vendor + delivery date only.
9. Click **Action** → **Save & Close**.
10. On the **Confirm Action** dialog ("Do you want to Save and Close?"), click **OK**.
11. Verify the Receiving Summary lists a new **PEPSI** row for `{delivery_date}`.

## Do not
- Do not Post/finalize receiving unless the owner explicitly asks.
- Do not invent received quantities or invoice numbers.
- Do not select `{BLUE_LINE_VENDOR}` when the task is Pepsi receiving.
- Do not check out or submit a Suggested Order as part of this skill.

## Report
Tell the owner: vendor, `{delivery_date}`, whether Save & Close succeeded, and the Receiving Summary confirmation.
