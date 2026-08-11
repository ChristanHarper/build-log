# 04. compliance tracking and printable forms

Charter transportation is a regulated industry. Drivers carry multiple
certifications with expiration dates, some of which get renewed more than
once inside a single tracking period. This file covers that tracking, and
separately, rebuilding two paper forms as accurate print-ready HTML.

---

[2026-07 range] CERTIFICATION TRACKING BUILD
DIRECTION: human, compliance manager needed a dashboard view of every
driver's certification status, not a spreadsheet.
BUILD: ai. status calculation (expired / expiring soon / ok), a printable
per-driver compliance form, a training-hours log tied to each driver's own
certification renewal date (not a shared calendar-year bucket, each person's
period starts on a different date). Certifications organized into four
license-class tiers instead of a single merged tag once it became clear
two of the originally-merged tiers actually needed different handling.

[range] MATCHING TWO REGULATORY FORMS EXACTLY
DIRECTION: human needed two official state training-record forms (referred
to here as T-01 and T-02) reproduced as fillable, printable HTML that
matches the real regulatory form layout closely enough to be accepted as
the genuine document, not an approximation.
BUILD: ai. rendered the real official form image as the print background
with data overlaid in the correct positions, rather than rebuilding the
form's visual design from scratch. This took a real number of narrow
follow-up fixes to get right: hour entries had to consistently use a
top-or-bottom half slot within their box rather than sometimes rendering
dead-center, a birth-month column had to visually split whenever a
tracking period's start and tail end both happened to land in the same
month, the training-period label needed several rounds of exact
formatting/orientation/sizing fixes to match the real form's own label
precisely, and a full training-period auto-fill plus a "reprint as of a
different year" option were added afterward.
NOTE: one of the calibration commits is logged as tuned directly from
where a specific person clicked on a reference image, this was manual,
pixel-level calibration work, not something inferred generically.

[range] BUG: date showing one day early
REPORTED: a systemic pattern, not one isolated case, dates across the
compliance forms consistently displayed one calendar day earlier than the
real date on file.
BUILD: ai traced it to the same root cause found separately in the fleet
inspections work: parsing a bare date string directly reads it as UTC
midnight, which displays as the previous day anywhere west of UTC. Fixed
with a timezone-safe date parser adopted here too.

[range] BUG: silently dropped field
REPORTED: a specific data field ("other terrain" type) wasn't saving.
BUILD: ai found it was only being held client-side and never actually
persisted to the server. Fixed to save it properly.

[range] BUG: unsaved changes lost silently
REPORTED: real training-period accuracy issues traced back partly to data
entry being lost without warning.
BUILD: ai fixed unsaved-change data loss, corrected training periods to
be properly birthday-anchored per person instead of a shared calendar
bucket, and improved T-01/T-02 print accuracy together in the same pass.

[2026-08-06] BUG: wrong expiration shown
REPORTED: compliance manager explained that one certification type can have
up to three renewal dates on file per driver (a renewal can happen more
than once inside one tracking period), and the dashboard was reading only
the first of the three, ignoring the other two.
BUILD: ai. Every place in the codebase reading that certification's date
(roster list, driver detail view, overall status calculation) was reading
slot one specifically instead of comparing all three and using the most
recent. Same bug existed for a second certification type too, in the
overall status calculation, undiscovered until this fix went looking for
it.
RESULT: status displays now compare all three dates and use the latest.
NOTE: found by asking the domain expert why the data was shaped that way
in the first place, not by guessing. Root cause was in application code,
not the data.

---

[range] PRINT-ACCURATE FORM RECREATION
DIRECTION: human needed two internal training/evaluation forms rebuilt as
clean, fillable, print-accurate HTML, replacing a scanned paper original.
BUILD: ai. Measured the real paper form's actual print dimensions from
its embedded font metadata rather than guessing a font size, matched line
density instead of just font size to keep the same real-world page count,
avoided any layout that would print a black bar (a common browser
print-CSS mistake with full-bleed background colors).
RESULT: two forms, each rebuilt to match the original's real printed size
and page count, editable HTML instead of a flattened scan.
NOTE: went through multiple visible revisions before landing on the final
layout, kept in the real commit history rather than squashed into one
clean commit.

---

## what I can say I understand now that I didn't before

- When a bug report doesn't match your understanding of the data, ask the
  domain expert why the data is shaped that way before assuming the code is
  wrong or the data is wrong. Here it was neither, the code just wasn't
  handling a real, documented data shape.
- Matching a printed document's real size means measuring the actual
  original, not eyeballing a font size number.
- `emulateMedia({media: 'print'})` in a headless browser does not actually
  paginate a document, it only toggles print CSS on the continuous on-screen
  layout. Real page-break verification needs an actual PDF render or a real
  print, not just a media-emulation check.
