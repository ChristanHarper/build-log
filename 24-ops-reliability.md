# 24. keeping it running: vendors, backups, failures

Nothing here is a feature. All of it is why the features kept working.

---

[2026-08-24] PRIVACY LEAK VIA MAIL RULE
CAUSE: a mail compliance rule on a shared inbox copied staff time-off
notes to a second, wider inbox.
FIX: internal notices now go out from an identity the rule doesn't see.

[2026-09-29] VENDOR BLOCKED THE HEADLESS BROWSER
CAUSE: the reservation platform started rejecting the headless browser's
user agent. FIX: plain HTTP, no browser. Same fix for the token login on
2026-11-02.

[2026-09-30] MAPS API DIED
CAUSE: a cloud free trial ended and address autofill stopped. Needed the
business owner to upgrade, since I can't spend company money. Back
2026-10-02.

[2026-10-12] TOO MANY REQUESTS
REPORTED: the vendor flagged about 1 request per second from us.
CAUSE: sync fetched full detail for every trip on every run.
FIX: skip detail for unchanged trips. Same fix for contacts 2026-10-19.

[2026-11-10] COMMIT -A
MISTAKE: a commit-all swept other people's unfinished work into a deploy.
FIX: reverted. Rule since: stage explicit paths only.

[2026-11-11] SMS BLOCKED BY CARRIERS
CAUSE: carriers began blocking any text containing the portal's domain.
The SMS API still returned "sent". Found by checking delivery status, not
send status.

[2026-11-14] FORCED PASSWORD CHANGE
CAUSE: the vendor forced a password change on the integration account.
Every integration broke at once. Fixed, plus a written list of every
place that credential lives.

[2026-11-11 to 2026-11-23] BACKUPS
BUILD: ai. the free database tier keeps no backups. Nightly encrypted
dumps of the database and HR files, weekly cold storage of the server,
all to a shared drive. A near-empty archive fails loudly instead of
uploading.
NOTE: a deploy kills a backup in progress. Deploys avoid the backup
window.

---

## what I understand now

- "Sent" is not "delivered". Check the status that matters.
- One credential in many places needs a written list of the places.
- An empty backup that uploads with a green check is worse than none.
