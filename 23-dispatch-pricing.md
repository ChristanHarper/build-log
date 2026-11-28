# 23. dispatch, scheduling and pricing, round two

---

[2026-08-17] DRIVER NOTES
BUILD: ai. notes on the availability board, plus a ranked call list.

[2026-08-18] FLIGHT TRACKER (scrapped)
BUILD: ai. per-trip flight status. Built and scrapped the same day: once
it existed, nobody needed it. Logged because it happened.

[2026-08-23] HOME DASHBOARD
BUILD: ai. replaced broken counters with an honest today/tomorrow view.
BUG: "unassigned" counts included deleted reservations.

[2026-10-26] DISPATCH BOARD + WORKLOAD
BUILD: ai. board view for tracking the day, driver workload page
(completed vs assigned hours).
LEARNED: paid driver hours ran about 10% above billed hours on hourly
trips. Handed to the owner as a business question, not a code fix.

[2026-10-27] OFFICE SCHEDULER
BUILD: ai. live sync, honest saves (shows a failure instead of
pretending), change history, editor permission enforced server-side.

[2026-11-12 to 2026-11-16] WEEKLY BOARD
BUILD: ai. read-only Mon-Sun whiteboard. Three layouts in four days
before staff settled on day columns.

[2026-09-14 to 2026-11-23] QUOTE CALCULATOR
BUILD: ai. multi-day billing, per-night surcharges, per-vehicle fuel
surcharge, card fee, pre/post-trip driver time.
BUG: fuel surcharge double-charged on all-inclusive airport transfers.

[2026-11-17] DYNAMIC PRICING
BUILD: ai. suggested rate by day from expected fleet use, plus a seasonal
discount/peak mockup for marketing.

[2026-11-18] TIME CLOCK FROM HOME
BUILD: ai. the office hardware clock only works on the office network.
Proxied through the office server behind its own signed gate cookie,
never cacheable.

---

## what I understand now

- Building the wrong thing fast is cheap if you delete it fast too.
- Some numbers the code surfaces are business decisions, not bugs.
