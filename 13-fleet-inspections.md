# 13. fleet and vehicle inspections

Fleet tracking integrated with the company's telematics vendor (GPS,
diagnostics, vehicle records), plus a regulatory 45-day inspection
tracking app.

---

[range] FLEET, STARTED MANUAL
BUILD: ai. fleet page originally backed by its own database collection,
manually maintained (add/edit/delete a vehicle by hand).
RESULT, later: switched to live telematics-vendor data as the source of
truth, dropped the manual collection entirely for anything the vendor
already tracked. Vendor-sourced vehicles made read-only in the UI (editing
a vehicle that syncs from an external source and gets overwritten next
sync is a dead end), manually-added vehicles stay editable, with a visible
badge distinguishing which is which. Vehicle types, type-specific fields,
and driver license-class requirements added on top.

[range] 45-DAY INSPECTIONS
DIRECTION: human, this is a real regulatory requirement (commercial
vehicles need inspection on a fixed interval), needed tracked properly
instead of on paper.
BUILD: ai. Attempted a live API integration first: probed the vendor's
API across several different endpoint paths and parameter shapes trying
to find inspection ("DVIR") data, none of the obvious ones worked
cleanly. Switched approach to a CSV export/import instead, which turned
out more reliable than continuing to probe an API that didn't clearly
expose this data.
RESULT: CSV import updates inspection records automatically, with search,
sort, progress bars, and export on the inspections page.
NOTE: the failed API-probing attempts are left in the log rather than
cleaned out. Trying an API integration and abandoning it for a CSV import
once the API proved unreliable was the right call, not a failure worth
hiding.

[range] BUG: DVIR fields didn't match
REPORTED: inspection date and odometer weren't auto-filling from lookup.
BUILD: ai found the vendor's field names didn't match what the code
expected (a timestamp field, a specific vehicle-ID mismatch between two
different vendor endpoints), normalized field names on the backend once,
instead of patching each place that read them individually. Separately
fixed a real date bug: inspection dates showed one day behind for anyone
using the app, a plain `new Date(dateString)` on a bare date parses as UTC
midnight and displays as the previous day west of the UTC line.
RESULT: dates and odometer readings display correctly.

[range] DRIVER SYNC
BUILD: ai added a job upserting driver records from the telematics
vendor's own driver list into the main personnel collection, so a driver
added on the vendor's side shows up in the portal without manual re-entry.

---

## what I can say I understand now that I didn't before

- When an external API doesn't cleanly expose what you need after a
  reasonable amount of probing, switching to a file-based import isn't a
  downgrade, it's the more reliable choice, and it's worth recognizing
  that switch point rather than continuing to force an API integration
  that keeps almost-working.
- `new Date('YYYY-MM-DD')` parses as UTC midnight. Anyone west of UTC sees
  the previous day. This same bug showed up in more than one place across
  this codebase before the pattern was recognized and a timezone-safe
  parser adopted as the standard.
- Normalize a third party's inconsistent field names once, at the point
  data enters your system, not separately in every place that later reads
  it.
