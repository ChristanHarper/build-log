# 01. portal core

Internal staff portal, built from zero. Replaced a mix of spreadsheets and a
third-party vendor's clunky admin UI for day-to-day office work.

---

[2026-05-11] INIT
DIRECTION: human. company needed an internal tool, nothing existed yet.
BUILD: joint. first commit was a headless-browser scraper (pulling data out
of the vendor system that had no usable API at the time) plus the first
page shell.
RESULT: repo created, first working scrape-and-display loop.
NOTE: false start included. First scraper broke against basic bot detection,
had to add a stealth plugin and a real user agent before it worked reliably.
Logged as-is, not cleaned up after the fact.

[2026-05-11 to 2026-05-18] SHELL + BRANDING
DIRECTION: human. gave the visual direction (colors, logo, name).
BUILD: ai. shared nav component, sidebar/topbar, theme file, mobile
responsive pass.
RESULT: consistent page shell reused across every page added afterward.

[2026-05-12 to 2026-05-13] DRIVER ROSTER + AVAILABILITY
DIRECTION: human, based on what office staff actually needed day to day.
BUILD: ai wrote the API routes and the page; human reviewed against real
data.
RESULT: roster CRUD, driver availability submission form, first import
script for legacy driver data.

[2026-05-18 onward] AUTH + PERMISSIONS
DIRECTION: human set the rule: different roles see different pages and can
take different actions, admin controls who has SSN/drug-test access
specifically (kept narrower than general manager access).
BUILD: ai implemented role checks on both the page-routing layer and the
API layer separately, not just hiding a button in the UI.
RESULT: multi-role auth, page-level and endpoint-level permission checks.
NOTE: caught during a later review that this needed BOTH layers checked
independently, a UI-only permission check is not a real permission check.

[2026-06 to 2026-07] EXPANSION
DIRECTION: human, feature by feature as new office pain points came up.
BUILD: ai, one page/feature at a time.
RESULT, in order added: dispatch board, fleet/vehicle tracking, driver
compliance tab, safety meeting log, hiring checklist tab, account
disable/reactivate flow (replacing hard delete), texting opt-in/opt-out
filter on the roster.

[2026-06-23] DB PERFORMANCE PASS
DIRECTION: human noticed the free-tier database was approaching its size
cap.
BUILD: ai wrote read-only audit scripts first (index usage, collection size
breakdown, dead-index detection) before touching anything live.
RESULT: found one field on the main records collection was storing an
unfiltered copy of a third-party API response and eating most of the
database. Slimmed it to only the fields actually used. Dropped redundant
indexes.
NOTE: read-only audit before any write is the pattern used for every
database change after this point too, not just this one.

[2026-07-22] DELETE TO DISABLE
DIRECTION: human, after realizing hard-deleting a user account broke other
features that still expected the record to exist.
BUILD: ai converted the delete flow to a disable/reactivate flow.
RESULT: accounts can be turned off without breaking things that still read
that record.
NOTE: this is the first entry in this log where a design decision from
earlier had to be reversed because a downstream consumer of the data wasn't
accounted for. Same class of bug shows up again later (see 02, dispatch
grid caching). Started keeping an explicit list of "what else reads this"
for shared data after this.

[range] ROLES AND PERMISSIONS, EXPANDED
DIRECTION: human wanted more than two roles, and page-level access that
could be configured, not hardcoded per role.
BUILD: ai rebuilt as four permission tiers with configurable per-page
access, plus nav visibility that follows the same configured permissions
instead of a separate hardcoded list (an earlier version had these two
things drift out of sync with each other).

[range] IDENTITY BUGS, PERSONNEL DATA
REPORTED: training records for a driver went missing after that driver's
profile was renamed.
BUILD: ai found the training log matched a driver by exact-string name
comparison, not by the record's own stable ID. A rename silently orphaned
that driver's whole training history, no error, just an empty tab.
Fixed to join on ID. Logged as the same class of bug as anything else in
this codebase that references "a person" by name string instead of ID.
NOTE: a separate, similar tool (a "merge two driver records into one"
utility) had its own version of this problem, an early version silently
failed to apply the merge. Rebuilt as explicit manual dropdowns instead of
automatic fuzzy matching, trading a little convenience for something that
reliably does what it says.

[range] DATA COMPLETENESS
DIRECTION: human found 9 employees were missing from the personnel
collection entirely, not a bug, just never imported.
BUILD: ai added them, and separately extended the employee-ID import
process to match on phone number with a confirmed-nickname override list,
since name-only matching against an external payroll ID source was
missing real people whose name on file didn't match exactly.

[range] SECURITY + RELIABILITY PASS
DIRECTION: human asked for a dedicated pass, not tied to one specific bug
report.
BUILD: ai found and fixed four separate reliability issues across
personnel, roster, and compliance in the same pass, plus general
architectural cleanup logged as its own commit rather than folded
silently into unrelated feature work.

---

## what I can say I understand now that I didn't in May

- A permission check done only in the frontend is not a permission check.
- Read-only auditing before any destructive database operation, every time,
  no exceptions, even for "quick" scripts.
- Shared data needs a written-down list of everything that reads it, or a
  later change silently breaks something nobody remembered depends on it.
- Hard delete is almost never the right default for a record other systems
  might reference.
