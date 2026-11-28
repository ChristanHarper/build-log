# 07. process, logged honestly

This file answers one question directly: who actually did what.

---

## division of labor, observed across every entry in this log

HUMAN, consistently:
- identifies the real problem from actual business operations, not a
  hypothetical
- sets priority and scope
- makes judgment calls that need business context an AI doesn't have
  (what's competitively sensitive, what a customer account should be
  charged, whether a decision needs sign-off from someone else)
- executes anything requiring an authenticated session in a real third-party
  console that can't be scripted from outside (ad platform setup, some
  vendor admin actions)
- tests the actual result against reality and reports back when a fix that
  looked correct wasn't
- reads and approves before anything customer-facing or billing-adjacent
  goes out

AI, consistently:
- writes the code
- investigates root cause when a bug report doesn't match the obvious
  explanation
- drafts content (emails, ad copy, documentation) grounded in facts it was
  given, not invented
- runs read-only checks before any destructive or live change
- flags risk and asks before an action that's hard to reverse (a live
  production write, a public repo, spending real money) instead of
  proceeding on its own judgment
- catches and logs its own earlier mistakes when new information shows one
  was wrong, instead of leaving it uncorrected

## corrections logged in this repo, specifically

Every numbered file above contains at least one entry where a first attempt
was wrong and a human caught it. Listed together here on purpose, so it's
not buried:

- 01: a permission check that only lived in the frontend
- 02: a "fixed" dispatch-cache bug that wasn't actually fixed, caught by
  the original reporter following up
- 02: an exact-match name search that silently assigned the wrong person
- 03: driver name search returning zero results on a full "First Last"
  query, a separate bug from the one logged in 02
- 03: conversation sessions keyed wrong, causing multi-turn corrections to
  not stick
- 04: a status calculation reading one of three possible values instead of
  comparing all three
- 05: an ad platform silently defaulting a setting back on after it had
  already been turned off earlier in the same session
- 11: multiple audit rules shipped, then deleted after real usage showed
  they were flagging normal behavior, not real errors
- 12: a mobile layout approach that had to be abandoned and rebuilt, not
  patched into working
- 13: an external vendor's field names not matching what the code
  expected, silently breaking auto-fill
- 04 and 13, same bug in two unrelated features: a bare date string parsed
  as UTC, displaying one day early
- 16: "no data" from a lookup defaulting to a positive answer instead of
  an explicit unknown state
- 20: the same bug again, an unknown trip status shown as "Booked"
- 20: a login lockout design that would have let one attacker lock out
  every client
- 21: a rider portal that accepted any run id (IDOR)
- 24: a commit-all that swept other people's unfinished work into a
  deploy
- 24: SMS reported "sent" for days while carriers were blocking it
- 25: a public itinerary that could expose a street address

Through August, none of these were caught by the AI reviewing its own
work in isolation. Every one was caught because a human looked at the
actual result, in the actual system, and said it was wrong.

From September on that changed in one specific way: a separate AI
security review pass before deploy became routine, and it caught the IDOR
in 21, the token leak in 21, and the lockout design in 20. The rest of the
later corrections (20's "Booked" default, 24's SMS, 24's commit-all) were
still caught by a human looking at the real result.

## what actually changed over three months

Early entries (18 and 01, May) show fixes applied directly. Later entries
show a read-only-check-first pattern, a written list of "what else
reads this data" before changing shared data, and a habit of asking a
domain expert why data looks a certain way before assuming the code is
broken. That pattern wasn't there from day one. It came from getting
burned by its absence, logged in the entries above, not from a rule
someone stated up front.

## on the repo you're reading right now

This portfolio itself was built the same way. Direction ("public repo,
company-safe, no exposed internals, written like a log, no em dashes") came
from a human. Content was written by AI, then this section, describing that
fact, was also written by AI. Read the rest of this repo with that in mind.
