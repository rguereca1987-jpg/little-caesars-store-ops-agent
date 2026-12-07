---
name: include-employee-in-harri-schedule
description: >-
  Use when toggling an employee's "Include in schedule?" on Harri
  (CoreHR Team → Employment Info).
---
# Include employee in Harri schedule

Set an employee's **Include in schedule?** flag on Harri so they appear (or stop appearing) on the schedule.

Assumes signed in to Harri as a manager with CoreHR access. Store context is usually **{HARRI_STORE_LABEL}**. If signed out, ask the owner to sign in with the browser tool, then continue.

## Inputs
- `{employee}` — person to update (name as shown on Team), e.g. Employee A
- `{include}` — `Yes` or `No` (default when the owner says "include them": **Yes**)
- `{store}` — optional; default **{HARRI_STORE_LABEL}**

## Steps
1. Open https://harri.com/dashboard/tts (or Home).
2. Confirm the location picker shows `{store}`. If it shows another location, open the picker and select `{store}`.
3. Open the main menu → **Workforce Management** → **Team** (https://harri.com/core-hr/team).
4. Find `{employee}` in the list (scroll or use search). Open their profile row.
5. If a **For your review** modal appears, dismiss it with **X** (preferred) or **Ignore** so the profile is usable — do not act on shift-trade / task items unless the owner asked.
6. Open the **Employment Info** tab (`…/tl-profile-details?…&tab=employmentInfo…`).
7. Under **Operational Information**, find **Include in schedule?** (may also read "Include in scheduling").
8. Open the dropdown and choose `{include}` (`Yes` = checkmark / included; `No` = excluded).
9. Wait for the green **Success - Updated Successfully** toast (or equivalent).
10. Report back: employee name, store, new Include-in-schedule value, and whether the success toast appeared.

## Do not
- Publish or edit the live schedule grid as part of this skill.
- Change pay, pin, max hours, or other Employment Info fields unless asked.
- Switch to a different store and leave it there; leave the picker on `{store}` when done.
- Embed or transcribe roster pins or credentials.

## Notes
- Path: Dashboard → set `{store}` → Workforce Management → Team → employee profile → Employment Info → Include in schedule? → Yes.
- Employee profile URLs look like `https://harri.com/tl-core-hr/tl-profile-details?user_id={id}&tab=employmentInfo&brand_id={brand}&source=TL` (ids vary per person).
