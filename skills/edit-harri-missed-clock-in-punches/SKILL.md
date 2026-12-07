---
name: edit-harri-missed-clock-in-punches
description: >-
  Use when editing missed or wrong clock-in times on Harri Punch management for
  the owner's store.
---
# Edit Harri missed clock-in punches

Fix missed (or wrong) clock-in times on Harri Punch management for the owner's store.

Assumes signed in to Harri as a manager. If signed out, ask the owner to sign in with the browser tool, then continue. Never invent a punch time.

## Inputs
- `{employee}` — name as shown on Punch management (e.g. Employee A)
- `{clock_in}` — exact time the owner gives (e.g. 9:50 AM). Never invent a time.
- `{date}` — punch date (default: today in `{TIMEZONE}`). Confirm if unclear.
- `{store}` — default **{HARRI_STORE_LABEL}**

## Steps
1. Open https://harri.com/punch-management (or Alerts → Missed Clock In at https://harri.com/clock-time/alerts to find who is missing).
2. Confirm location is `{store}`; fix the picker if it drifted to a different store.
3. Set the date to `{date}`.
4. Find `{employee}` in the list.
5. Edit **Clock in** to `{clock_in}` only. Do not change clock out, breaks, or other employees unless asked.
6. Save / confirm the edit. Wait for success feedback.
7. Report before → after for that employee and date.

## Do not
- Invent punch times — always use the time the owner states.
- Approve timesheets or publish schedules as part of this skill unless separately asked.
- Send workplace chat or candidate messages.
- Edit minors differently except follow any on-screen warnings; still apply the time the owner gave.

## Notes
- Path: Punch management → row pencil/edit → set clock in → save.
- Example only (do not reuse these as real punches): Employee A → 9:50 AM; Employee B → 10:40 AM.
