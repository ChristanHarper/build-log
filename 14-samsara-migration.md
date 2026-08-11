# 14. migrating years of maintenance history into a vendor's API

Standalone project: the company had years of vehicle service history in
old log text, and the fleet telematics vendor's system has its own formal
Work Order concept that nothing had ever been written into. Goal: get the
real historical record into the vendor's system, correctly dated, without
just re-entering everything by hand.

---

[range] THE PROBLEM
DIRECTION: human had the raw historical data (a CSV export of service
logs), wanted it as real, correctly-dated, closed Work Orders in the
vendor's system, not just a note somewhere.
BUILD: ai. This took a genuinely large number of attempts to get the
vendor's API to accept a backdated, closed Work Order at all. Logged
straight rather than cleaned up:

- First assumption: create a Work Order already in a completed state.
  Tried passing a completion timestamp directly in the create request.
  Didn't work as expected.
- Tried creating the Work Order in an open state, then transitioning it
  closed with a backdated completion time as a separate step. This is
  what actually worked, but only once the right combination of fields was
  found.
- Cost data rejected repeatedly until it was correctly understood the
  vendor expects cost on the service-task-instance sub-object, not on the
  top-level Work Order or on a generic "items" field.
- PATCH/GET/DELETE paths for a Work Order turned out to be flat
  (non-nested) in a way that wasn't obvious from the first attempt.
- A $0/blank-cost log entry was initially treated as skippable, then
  correctly re-classified as real event history worth migrating anyway,
  a repair can legitimately cost nothing (warranty, in-house labor) and
  that's still a real record.

RESULT: a working create-then-close-then-backdate sequence, wired into a
resume-safe migration script (skips records already migrated, drops stale
references to records that no longer exist on the vendor's side, so a
partial run can be safely re-run rather than needing to start over).

---

## what I can say I understand now that I didn't before

- Reverse-engineering an API's real accepted shape by systematically
  varying one thing at a time (where the cost field lives, whether a
  timestamp can be set at creation vs. only via a later transition) and
  logging what changed is slow but it's how you actually find undocumented
  behavior, not by reading between the lines of incomplete docs.
- A "resume-safe" migration script (safe to re-run without duplicating
  work already done) is worth the extra design effort any time a migration
  might need more than one attempt, which is most of the time in practice.
- Don't quietly drop data that looks like an edge case ($0 cost) without
  checking whether it's actually meaningful. It was.
