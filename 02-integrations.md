# 02. third-party integration work

The company runs its actual dispatch/reservations on a third-party vendor
platform. That platform's public API only covers part of what the business
needed. This file logs the integration work, generalized. Exact endpoints,
auth mechanics, and vendor-specific quirks are deliberately left out.

---

[2026-05] FIRST SYNC: BROWSER SCRAPER
BUILD: ai. no usable API existed yet at this point, sync ran through a
headless browser driving the vendor's own admin website, same mechanism
as the very first commit in this whole project (see foundations file).
NOTE: this was later replaced entirely, kept here because the replacement
is worth logging as a real architectural upgrade, not because the first
version was a mistake, it was the only option at the time.

[2026-05 to 2026-06] REPLACED WITH REAL HTTP SYNC
DIRECTION: human, wanted the sync off browser automation, which is slow
and fragile, and onto real HTTP calls once enough of the vendor's actual
API surface was understood.
BUILD: ai. combination of a documented REST API (partial data, needs an
auth token minted through a login flow, not a plain API key) and a
legacy internal endpoint the vendor's own admin UI uses (faster, but
returns summarized/truncated data, notably a placeholder image instead of
real text for any reservation note). Sync job merges both, including a
separate step that harvests a bearer token by driving the vendor's newer
web app just far enough to capture the token it mints on login, then uses
that token for direct API calls afterward rather than browser-driving the
whole flow every time.
RESULT: scheduled sync job, two-tier (fast rolling window + slower full
backfill), running unattended, no browser needed for the steady-state
sync path.

[range] BUG: money fields silently truncated
REPORTED: found during a data-quality review, not a customer report.
BUILD: ai found the vendor API returns money fields as formatted strings
with thousands separators ("1,100.00"), and the code was parsing them with
a plain float parser that stops at the first non-numeric character, so
any trip total over a thousand dollars silently became "1", losing
everything after the comma.
RESULT: strip separators before parsing, applied everywhere a vendor money
field gets read, not just the one place it was first found.

[range] REMOVED (GHOST) RECORDS
BUILD: ai added a check to remove locally-synced trips that no longer
exist on the vendor's side at all (deleted upstream), so a cancelled or
merged reservation doesn't linger in the internal database forever.

[2026-07] CUSTOMER-FACING BOOKING PATH
DIRECTION: human, wanted a second, cleaner API surface (separate from the
admin-facing one above) wired in for creating new reservations
programmatically.
BUILD: ai implemented the client, then it got superseded a few weeks later
by a different creation path (below) once its real-world limits showed up.
RESULT: rate lookup still uses this path. Reservation creation does not
anymore.

[2026-07] BULK-IMPORT RESERVATION CREATION
DIRECTION: human, after the first booking path above couldn't do what an
AI assistant feature (see 03) needed it to do.
BUILD: ai found and used an internal bulk-import mechanism the vendor
platform exposes for a different purpose (mass CSV-style reservation
creation), repurposed for single-reservation creation from the assistant.
RESULT: this became the actual production create path.

---

## incident: stale dispatch data after a write

[2026-08-04] REPORTED
A staff member reported that editing a reservation's pickup address showed
correctly in the edit form, but the main dispatch screen kept showing the
old address until they manually reopened and resaved it.

DIRECTION: human reported the bug, asked for a permanent fix, not a
one-off patch, explicitly said "this may not be my mistake" (it wasn't).

BUILD, attempt 1: ai found that the vendor's dispatch screen reads from a
separate cached copy of the data, not the same record the API writes to.
Attempted fix: re-trigger a save on the record through the vendor's own
admin UI (via browser automation) after every API write, on the theory that
any save would refresh the cache.
RESULT: looked correct in testing. Was not.

REPORTED AGAIN: same staff member had to manually open, edit, and resave
each affected reservation themselves for it to actually refresh, meaning
attempt 1 did not work in practice.

BUILD, attempt 2: ai re-investigated with browser automation screenshots
instead of assuming, and found the actual mechanism: the vendor's UI only
refreshes a specific field's cache when that specific field's own edit
control is opened and resubmitted, a generic top-level "save" does not
propagate. Rebuilt the fix to open and resubmit only the specific field
that changed, with a safety check to make sure it hits an "update in place"
control, not a control that would instead create a duplicate entry.
RESULT: confirmed working across every reservation edit made after this
fix shipped, not just the one bug report.

NOTE: this is logged with the first wrong fix left in, on purpose. First
attempt looked done, wasn't. Only found out because the person who reported
it followed up.

---

## incident: wrong driver silently assigned

[2026-07-30] REPORTED
An earlier fix (narrowing a name search down to one driver when a search
term matched multiple people) used exact string matching. A staff member
typed a common short form of a driver's first name. It matched a different,
inactive driver record instead of the intended active one, and the
reservation got assigned to the wrong (inactive) driver with no error
shown anywhere.

DIRECTION: human reported the specific wrong-assignment case.

BUILD: ai traced it to the exact-match logic, replaced with prefix
matching in both directions with a minimum length guard, so a nickname or
short form still resolves correctly. Separately found and fixed a second,
worse problem while investigating: writing a driver assignment to an
inactive driver record succeeds with no error from the vendor's API, but
silently does not apply. Added a check that refuses an inactive-only match
up front, and a second check that reads the record back after any driver
assignment to confirm it actually took before telling staff it succeeded.

RESULT: two separate bugs fixed from one report, the second one worse than
the first (a silent no-op is harder to notice than a wrong assignment).

---

## what I can say I understand now that I didn't before this

- A fix that passes your own test is not the same as a fix that's actually
  correct. Ask the person who reported the bug to confirm it, don't assume.
- Some platforms return a success response for a write that silently did
  not apply. Read the record back and check, don't trust the response code
  alone.
- Reverse-engineering an undocumented mechanism (browser automation against
  a UI, screenshot by screenshot) is a legitimate engineering technique when
  the documented API doesn't cover what you need, not a hack to be
  embarrassed about, as long as it's done carefully and verified.
