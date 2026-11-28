# 25. tours site and marketing hub

---

[2026-09-14] PER-SEAT TOURS
BUILD: ai. per-seat sales with card checkout, manual bookings, SMS blast.

[2026-11-03] TOURS SITE
BUILD: ai. a separate public brand on its own domain, served by the same
portal by hostname, with a control panel and a poster studio.
BUG: the CDN served stale CSS with new pages. Asset URLs now versioned.

[2026-11-04] PAUSED
DIRECTION: human paused it pending a state regulator's answer on per-seat
sales. Reopened 2026-11-23 selling whole tours only, per-seat behind a
switch.

[2026-11-23] REQUEST A TOUR
BUILD: ai. request form, typo catching (phone check, email-domain
did-you-mean), office-ready email, hide-price switch.
BUG: the public itinerary could expose a street address. Public text now
uses stop names only, and a stop with an address must have a name.

[2026-11-09] MARKETING HUB
BUILD: ai. seasons, a mailing list read live from the directory, approved
email sending. Sending stays off until email authentication is done.

---

## what I understand now

- Regulatory questions decide product scope. The switch exists so the
  answer can change without a deploy.
