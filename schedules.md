# Schedules

All five jobs ship **off**. Do not enable any of them until the owner says to, and only after setup in `skills/lc-store-ops-getting-started/SKILL.md` is complete. Times are in `{TIMEZONE}`. Cron expressions below are examples — replace the clock times with `{BRIEF_TIME}`, `{PACK_TIME}`, `{COUNT_DAY}`, `{DEADLINE_DAY}`, and `{DEADLINE_TIME}` from `config.yaml` before turning a job on. Give the cron and the prompt to your platform's scheduler. Orders stay draft-only and never check out.

Set `CRON_TZ={TIMEZONE}` on the host if the scheduler supports it.

---

## 1. Morning brief

- Enabled: **no**
- When: daily at `{BRIEF_TIME}`
- Example cron: `0 7 * * *`  (7:00 daily; adjust to `{BRIEF_TIME}`)

Prompt:

```
Build today's morning brief PDF for store {STORE_NUMBER} in {TIMEZONE}.
Use the Gateway morning pack and Harri labor for this store only. Real data only; never invent numbers.
Include: a quick look; what sold (Top 7 by units and by dollars, with the configured rollups, Combos = Include); 4-week sales and round pizzas used; day scheduled vs day allowed from {LABOR_CHART}; weather; sports and local events within {LOCAL_RADIUS}. Include net sales only if {SHOW_NET_SALES} is yes. Omit empty sections. Use plain, crew-friendly wording.
Deliver the PDF to {RESULTS_CONTACT}. Do not post to {COMMS_GROUP} or {LEADERS_GROUP} unless the owner already approved posting today, and only after the signed-in Harri profile matches {POSTING_PROFILE}.
If the pack or a sign-in is missing, report the exact blocker and stop.
```

---

## 2. Gateway sign-in check plus pack

- Enabled: **no**
- When: daily at `{PACK_TIME}` (optionally run a sign-in-only check about 15 minutes earlier)
- Example cron: `0 7 * * *`  (adjust to `{PACK_TIME}`)
- Optional earlier check: 15 minutes before `{PACK_TIME}`

Prompt:

```
For store {STORE_NUMBER} on LCE Gateway ({GATEWAY_URL}, username {GATEWAY_USERNAME}):
1) Confirm the browser session is signed in and the header is this store, not another store. If signed out, message {RESULTS_CONTACT} with the blocker and stop. Do not type a password. Ask the owner to sign in if needed.
2) If signed in, build the daily data pack (Combos = Include, configured rollups). Include: last same-weekday net and rounds; Top 7 by units and by dollars; 4-week averages; prior-day cashier over/short and running total; hourly pizza and Crazy Puffs.
Save a dated JSON pack and a latest.json with the file tool, then tell {RESULTS_CONTACT} that the pack is ready — or report the exact blocker. Real data only. Do not post anywhere.
```

---

## 3. Harri timesheet weekday check

- Enabled: **no**
- When: weekdays at the time the owner chooses (example: 5:00)
- Example cron: `0 5 * * 1-5`

Prompt:

```
Review Harri timesheets for store {STORE_NUMBER} (selector {HARRI_STORE_LABEL}) for the current day in {TIMEZONE}.
Open Workforce Management → Timesheet, Day view. Report counts for All, Approved, Pending, and Errors, plus any blockers and whether Approve All would be needed.
This is review only. Never approve timesheets, edit punches, or publish a schedule. Deliver a short report to {RESULTS_CONTACT}. Stay quiet only if the owner asked you not to write when nothing is pending and nothing is wrong.
```

---

## 4. Weekly inventory count

- Enabled: **no**
- When: `{COUNT_DAY}` at the time the owner chooses (example: 20:30)
- Example cron: `30 20 * * 1`  (adjust the weekday to `{COUNT_DAY}`)

Prompt:

```
Open or create this week's Altametrics inventory count for store {STORE_NUMBER} ({ALTAMETRICS_STORE_ID}). Use WEEKLY frequency only. Do not create a duplicate if a WEEKLY sheet already exists.
Leave quantities blank until the owner supplies counts. Never Post the count. Never submit or check out any order.
Tell {RESULTS_CONTACT} that the blank WEEKLY sheet is open and waiting on counts, or report the exact blocker (including a signed-out session).
```

---

## 5. Weekly deadline check

- Enabled: **no**
- When: `{DEADLINE_DAY}` at `{DEADLINE_TIME}`
- Example cron: `0 9 * * 1`  (adjust to `{DEADLINE_DAY}` and `{DEADLINE_TIME}`)

Prompt:

```
Read-only deadline check for store {STORE_NUMBER}. In one short message to {RESULTS_CONTACT}, report status for:
- the Harri schedule (ready / waiting on the owner / blocked)
- the {BLUE_LINE_VENDOR} order vs {BLUE_LINE_DEADLINE}
- the {PEPSI_VENDOR} order vs {PEPSI_DEADLINE}
Say only whether each item is ready, waiting on the owner, or blocked, and name the blocker. Do not submit orders, check out, post counts, or publish a schedule.
```
