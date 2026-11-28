# 21. corporate shuttle demo for an RFP (not won)

A corporate prospect put out an RFP for an employee shuttle. The company
answered it with a working system instead of a slide.

---

[2026-09-10 to 2026-09-15] BUILD
DIRECTION: human scoped it to what the RFP asked for, item by item.
BUILD: ai. staff dashboard, rider portal, partner API, named pickup
routes, live map with road-following routes, live traffic ETA with a
buffer, live fleet map, onboard camera snapshots, a safety/compliance
dashboard written to one specific RFP question, and a ridership raffle by
QR scan.
SECURITY: two real bugs caught in review:
- IDOR: the rider portal accepted any run id. Now scoped to the rider and
  the date.
- the phone-verified raffle scan returned the rider's real portal token.

[2026-09-15] SPLIT
BUILD: ai. live bus position moved to staff only. Riders get an ETA, not
a location.

[2026-11-11] SHUT DOWN
RESULT: proposal not won. Code removed, data kept.

---

## what I understand now

- A demo built for a sale is production the minute a real rider scans a
  code. Same security bar.
- Removing code you no longer need is part of the job.
