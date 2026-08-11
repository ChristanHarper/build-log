# 15. billing, revenue, and the quote calculator

Three related but separate tools: a per-trip billing detail view, a
revenue/accounts-receivable dashboard, and a customer-facing quote
calculator with a real rate model behind it.

---

[range] BILLING DETAIL VIEW
BUILD: ai. per-trip timeline panel, two columns (scheduled vs. actual)
side by side, 24-hour time throughout to avoid AM/PM ambiguity in a
detail view meant for fast scanning, a settlement feed listing completed
trips not yet settled.
NOTE: the scheduled-vs-actual data itself has real quirks in how the
vendor platform reports it, covered separately in the integrations file,
this entry is specifically about the billing UI built on top of that
data, which went through its own several redesigns as the underlying data
model changed under it (a regression at one point left only one trip
rendering at all, caught and fixed same day).

[range] REVENUE DASHBOARD
BUILD: ai added a dedicated revenue/accounts-receivable view, plus
trimming the billing feed to exclude a large nested field copied wholesale
from the vendor's API that wasn't used here and was slimming page load
noticeably once removed (roughly 1MB per page response before the trim).

---

## quote calculator

DIRECTION: human wanted a fast internal tool to quote a trip using the
company's real rate sheet and real traffic-aware drive times, not a rough
manual estimate.
BUILD: ai. Real 2026 rate model (tiers, day-of-week minimums, distance
banded airport transfer pricing), garage-to-garage routing shown and
toggleable so the math is visible, not just a total, live/predicted
traffic requested on every calculation instead of falling back to typical
conditions. A monthly API-usage guard added app-wide (warn at 75% of
budget, hard stop at 90%) after realizing an unmetered tool calling a
paid routing API on every keystroke had no ceiling on cost.
NOTE: the internal nickname for this tool ("Mateo's Calculator") stuck
and made it into the actual UI label.

---

## spreadsheet function library

DIRECTION: human wanted trip data usable directly inside a spreadsheet
for ad hoc reporting, without a developer needed for every one-off
report.
BUILD: ai wrote 33 custom spreadsheet functions (`TRIP_*`) as a script
library, plus a settings panel documenting each one, plus a "copy script"
button that injects a live access token automatically so a non-technical
user doesn't have to handle credentials by hand to use it.

---

## what I can say I understand now that I didn't before

- An unmetered call to a paid external API from a tool anyone on staff can
  open has no natural ceiling on cost. Usage guards belong in from the
  start on anything hitting a metered API, not added after a bill is a
  surprise.
- A large nested field copied wholesale from a third-party API response
  "just in case it's needed" has a real, measurable cost (roughly a
  megabyte per page load in this case) if it's not actually used anywhere.
- Making the underlying math visible (each leg of a route, not just a
  final number) is what actually lets someone else trust or verify a
  calculated total, a bare number invites "is this right?" with no way to
  check.
