# 22. HR platform, access by job role

Hiring and employee files were paper plus a roster page. This became the
largest single build in the log.

---

[2026-11-04 to 2026-11-08] ONBOARDING
DIRECTION: human got the order from the safety team and legal: what has
to happen before an offer, what after.
BUILD: ai. per-position onboarding tracks, DOT checks before the offer,
document scanner, document dashboard, attorney review packets.
SECURITY: uploaded PDFs verified by their actual bytes, nosniff on file
routes. "Ask for a change" requests replaced direct edits after one
accidental whole-document replace.

[2026-11-09] ACCESS BY JOB ROLE
BUILD: ai. job roles with View/Edit per area became the only access
system. Old ranks and allow-lists retired. Trial mode to preview a role.
BUG: special-permission paths matched differently from how the web server
routes paths, and HEAD requests weren't covered. Both fixed.

[2026-11-11] HR PLATFORM
BUILD: ai. people tab (every employee's file), roles on each person with
pay per role and history kept, separations, HR calendar, changes,
reports, a nightly consistency check, and the air-brake restriction now
reaching dispatch from HR.
RESULT: the old roster page retired.

[2026-10-29 to 2026-11-12] NAME CLEANUP
BUILD: ai. a legal-name standard, then one worklist for making every
system spell each person's name the same.

[2026-10-27 to 2026-11-17] COMPLIANCE
BUILD: ai. learner's permits, renewal windows, an out-of-state permit,
to-do tab, weekly email, CDL class checked against endorsements.

[2026-11-25] APPLICANTS
BUILD: ai. website job applications land in HR. Staff respond from there.

---

## what I understand now

- HR software is mostly ordering: which step legally comes before which.
  The code is easy once someone who knows the rules writes the order down.
- Permission rules have to match paths the same way the router does, or
  they are a second, different router with gaps.
