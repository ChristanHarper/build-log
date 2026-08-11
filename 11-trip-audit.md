# 11. trip audit: a rules engine that got tuned against real false positives

A rules-based system flagging likely data-entry errors in reservations
synced from the third-party vendor platform (mismatched times, missing
fields, unassigned drivers close to departure, that kind of thing), so
office staff catch problems before a trip runs instead of after.

---

[range] BUILD
DIRECTION: human wanted upcoming trips checked automatically instead of
someone manually scanning the list.
BUILD: ai. numbered rule set (RULE-002, RULE-004, RULE-008, and others),
each rule a plain function against a trip record, results shown as cards
with company/passenger/driver/time/service/vehicle/routing visible without
an extra click.
RESULT: audit view, filterable by rule, with a real Gmail lookup button per
flagged trip so a staff member can jump straight to the relevant customer
thread.

## rules added, then several removed, on purpose

This is the part worth logging in detail: a meaningful number of the
original rules got deleted after shipping, not because the code was wrong,
because the rule itself turned out to be noise in practice.

- **Same pickup/dropoff address** flagged as an error, then removed.
  Round trips are common and intentional, this rule was flagging normal
  bookings.
- **No driver assigned** flagged as an error, then removed. Unassigned is
  the normal state until dispatch gets around to it, not itself a problem,
  this rule added noise without adding signal.
- **Overpayment check** removed after producing too many false positives
  against real pricing variation.
- **Duration mismatch** rule initially compared booked duration to real
  elapsed time on completed trips and flagged constantly, since real trips
  naturally run long or short. Fixed by skipping completed trips entirely
  for that specific check, and separately fixed to correctly parse 24-hour
  time so genuine AM/PM data-entry errors still got caught.
- **Missing addresses, same PU/DO as its own flag, no passenger listed**
  added later as three new, narrower rules once the noisier originals were
  cleared out.

## workflow additions after the rules stabilized

DIRECTION: human wanted a way to mark something as "seen, being handled"
without it either disappearing or staying in the main flagged list
forever.
BUILD: ai added a "Needs Review" escalation state, separate from resolved,
with its own panel. Lookback window tuned from 1 day to 3 days after
missing late status changes, then the window itself reverted back to
"today onward" once that trade-off was better understood. Actively-running
trips excluded from the audit entirely, since flagging a problem on a trip
already in progress isn't actionable.

---

## what I can say I understand now that I didn't before

- A detection rule that fires on normal, intentional behavior is worse
  than no rule at all, it trains people to ignore the whole system. Delete
  it rather than leave it generating noise "just in case."
- Tune a rule against real data before assuming the logic is right. Several
  of these rules looked correct on paper and only proved noisy once run
  against actual trip volume.
- A review queue needs a state between "flagged" and "resolved," otherwise
  staff either resolve things prematurely to clear the list, or the list
  becomes something everyone learns to ignore.
