---
name: approve-harri-timesheets
description: >-
  Use when logging into Harri and reviewing or approving daily timesheets /
  payroll punches for a store (default {HARRI_STORE_LABEL}).
---
# Approve Harri Timesheets

Log into Harri, open Workforce Management → Timesheet for a store/day, review pending timecards, and approve them (Approve All or per-row).

## Assumptions
- Use a signed-in browser session for Harri. Do not write passwords to files.
- **Consequential:** never click the final **Approve All** (modal confirm) or per-row **Approve** unless the owner has explicitly asked to approve for that store and date in this conversation. If they only asked to "open" or "review" payroll/timesheets, stop after the list is visible and report pending counts — do not approve.
- Default store is **{HARRI_STORE_LABEL}**.

## Fixed details
- Login: `https://harri.com/user/login`
- Timesheet URL shape: `https://harri.com/clock-time/timesheet?tab=ALL&date={YYYY-MM-DD}&type=DAY`
- Sign-in: use the platform's secret store or environment variables, then complete sign-in with the browser tool. Never store a password in a skill or in chat.
- Path: Dashboard (`/dashboard/tts`) → store selector → main menu → **Workforce Management** → **Timesheet** (under Timekeeping)

## Inputs
- `{store}` (optional) — store label in the top-left selector (default `{HARRI_STORE_LABEL}`)
- `{date}` (optional) — calendar day to approve as `YYYY-MM-DD`. If the owner says "yesterday" / "Friday", resolve to a concrete date in `{TIMEZONE}` before running.
- `{mode}` (optional) — `review` (default if unclear) or `approve` (only when the owner clearly asked to approve)

## Steps
1. Open `https://harri.com/user/login`.
2. If already signed in as the owner, skip to step 4. Otherwise sign in with credentials from the secret store or environment variables (never type a password into files or chat), then click green **Log in**.
3. Land on Dashboard (`/dashboard/tts` or similar).
4. Open the top-left store selector. Choose `{store}` (default `{HARRI_STORE_LABEL}`). Wait for the dashboard to refresh for that store.
5. Click the hamburger / **Show main menu** (top-left). Expand **Workforce Management** if needed, then click **Timesheet** under Timekeeping.
   - Direct URL also works: `https://harri.com/clock-time/timesheet?tab=ALL` (then set date).
6. If a **For your review** / shift-trade modal appears, click **Ignore** (unless the owner asked about shift trades).
7. Set the day view to `{date}`:
   - Use the date chevrons next to the centered date label, or navigate so the URL includes `date={YYYY-MM-DD}&type=DAY`.
   - View should be **Day**.
8. Note status tabs: **All**, **Approved**, **Pending**, **Errors**. Read the employee table (Employee, Scheduled, Clock In/Out, Hours Worked, Unpaid Breaks, OT, Actions).
9. If `{mode}` is `review` only: report pending/approved/error counts and any odd rows (warnings, unpaid breaks, unscheduled). **Stop. Do not approve.**
10. If `{mode}` is `approve` and the owner confirmed this store/date:
    - Prefer **Approve All** when every pending card for the day should be approved.
    - In the **Approve All Timecards** modal ("Are you sure you want to approve all the timecards for {date}?"), click **Approve All** to confirm.
    - Or click per-row **Approve** for specific employees only.
11. Confirm success: rows show green **Approved**, **Pending** count drops (for example, Pending falls to zero), **Approve All** may grey out.

## Report back
- Store and date used
- Pending / Approved / Errors counts before and after
- Whether you only reviewed or actually approved
- Any rows that looked unusual (errors tab, warnings, long OT, unpaid breaks)
- Optional screenshot of the timesheet

## Do not
- Approve without an explicit owner ask for that store and date
- Store or transcribe passwords
- Edit declared tips / distribute cash / change punch times unless asked
- Leave a different store selected than the one the owner named
