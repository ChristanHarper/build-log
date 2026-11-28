# 20. client-facing portals and a gmail add-on

Three ways for customers, and the staff answering them, to stop going
through email for everything.

---

[2026-08-26 to 2026-08-27] EVENT ACCOUNT TRIP PORTAL
DIRECTION: a large recurring event client needed to submit many rider
trips per event.
BUILD: ai. trip-type wizard, multi-passenger, address autocomplete, flight
status, bulk upload. After the first round of user testing: 4-tier client
roles, an approval workflow, email invites.
NOTE: an escaping helper missed quotes. XSS fixed same day, before use.

[2026-10-05] GMAIL SIDEBAR ADD-ON
DIRECTION: human compared a paid CRM sidebar against building one. Chose
build.
BUILD: ai. read-only Workspace add-on: the sender's account and trips
next to the email, backed by the portal's API.

[2026-10-20 to 2026-11-11] CLIENT BOOKING PORTAL
DIRECTION: let regular clients book and track their own trips.
BUILD: ai. clients sign in with their existing reservation-platform login
(no second password), per-client rate card filled from the quote
calculator, trip list for the whole account, email-my-trips PDF/CSV, live
trip progress (assigned, en route, on location, picked up, dropped).
SECURITY: login guessing limits took six commits in one evening:
per-email and site-wide limits, then no global lockout (that lets one
attacker lock everyone out), slow failures instead, reserve the slot
before the upstream check, refund it only on success, fail closed.
BUG: an unknown trip status displayed as "Booked". Same shape as the "no
data means available" bug in 16. Now shows unknown.
RESULT: live 2026-11-10, one sign-in page for every client.

---

## what I understand now

- Reusing a login the customer already has beats inventing a new one, but
  the rate limit is then yours to get right, not theirs.
- A lockout that blocks every account after N failures is a denial of
  service you built yourself.
