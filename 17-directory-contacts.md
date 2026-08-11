# 17. one customer directory across every channel

Customers show up in several different places (reservations, texts,
emails) that didn't originally share an identity. This is the work that
unified them into one real directory page.

---

[range] BUILD
DIRECTION: human wanted one sortable company/customer directory instead of
identity scattered across whichever system happened to touch a person
last.
BUILD: ai. matches and merges phone/email/account-number identity across
channels into one directory, auto-seeds affiliate contacts straight from
real trip history instead of requiring manual entry for every new
account, tracks the vendor platform's own account number as the
authoritative key for a company rather than trusting a free-text company
name field (a name can be entered inconsistently, an account number
can't).

[range] STAFF EXCLUSION
REPORTED: staff who occasionally show up as a passenger on a booking (an
employee's own airport pickup, for example, booked under an internal
house account) were appearing in the customer directory as if they were
real clients.
BUILD: ai filtered active staff (matched by phone/email against the
personnel collection) out of the customer contact sync, self-healing on
every run, so a new hire or a departing employee is picked up
automatically without a manual list to maintain.

[range] EXPORT
DIRECTION: human wanted the directory usable outside the portal too.
BUILD: ai added CSV and vCard export, and a separate sync pushing the
directory into the company's shared Google Contacts (organized under five
labels) so it's usable from phones and email clients directly, not just
inside the portal.

---

## what I can say I understand now that I didn't before

- A free-text name field is not a safe key to match records on. A stable
  ID (here, the vendor platform's own account number) survives typos and
  formatting differences that a name comparison won't.
- A filter that depends on a manually maintained list (which staff to
  exclude) rots the moment someone forgets to update it. Matching against
  the same live personnel data used everywhere else in the app instead
  means the exclusion stays correct automatically as staff come and go.
