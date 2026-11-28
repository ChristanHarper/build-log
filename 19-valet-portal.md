# 19. valet portal: gig staff, shifts, pay periods

Event valet, traffic control and clean-up crews are gig staff, not
drivers. Before this they were scheduled by text message and spreadsheet.

---

[2026-08-12] BUILD
DIRECTION: human wanted gig crews to see and claim shifts themselves, with
the office keeping control of who actually works.
BUILD: ai. self-service portal, roster admin, real pay rates imported from
the payroll sheet, crew list written into the reservation platform's trip
notes so dispatch sees it without opening the portal.
RESULT: shipped same day, full roster bulk-imported.

[2026-08-12] BUG: "Last First"
REPORTED: lead assignments from the reservation platform didn't match.
CAUSE: the platform sometimes sends a driver name as "Last First".
FIX: match both orders.

[2026-08-12] MULTI-ROLE MODEL
BUILD: ai. one person can hold valet, traffic control and clean-up at
once, each with its own pay. A real driving-eligibility guard on roles
that move cars, not a checkbox.

[2026-08-16] TWO-WAY SYNC
BUILD: ai. the portal's chosen lead now pushes back onto the platform's
driver field. Mismatches shown on the job card with a one-click fix.

[2026-09-02 to 2026-09-09] CONTROLS
BUILD: ai. approval gate on claims, backout audit trail, pay periods,
hour adjustment, lead review of crew hours, clock-in blocked before a
window opens, GPS on every punch, and the exact reason shown when a punch
has no GPS (permission denied vs timeout vs unsupported).
NOTE: the trip-notes writer could have deleted a list a staff member
typed by hand. Fixed to only ever append below it, never remove it.

[2026-09-03] BUS CLEANING LOG
BUILD: ai. visit log for the detail crew, cross-checked against the office
hardware time clock.
BUG: the clock's export silently ignored the date range unless an
undocumented type parameter was also sent. Every result looked plausible.

[2026-11-10] WRONG NUMBERS
BUILD: ai. texts the carrier rejects for a bad number now flag "possible
wrong number" on the valet, instead of the portal saying "sent".

---

## what I understand now

- A gig workforce needs the same audit trail as payroll, because it is
  payroll. Every hour edit, backout and approval is logged.
- An export that ignores a filter and returns everything is worse than one
  that errors. Check the edges of the result, not just that it came back.
