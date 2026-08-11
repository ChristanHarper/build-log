# 18. foundations, the actual origin

Chronologically first. 719 commits total in the portal repo as of this log.
This file covers the first dozen or so, before any of the systems in the
earlier files existed.

---

[2026-05-11] INITIAL COMMIT
DIRECTION: human. no internal tool existed, the only source of the data
that mattered was a third-party vendor's admin website with no usable API
at the time.
BUILD: ai wrote a headless-browser scraper against the vendor's UI
directly (log in, click through, download).
RESULT: first working scrape.
NOTE: broke immediately against basic bot detection. Fixed same day with a
stealth plugin and a real user agent. Left in the log as two separate
commits, not squashed into one clean "add scraper" commit.

[2026-05-11] FIRST REAL PAGE
BUILD: ai. bus availability view, a shared nav component, a manual sync
button, a dashboard landing page.
RESULT: first thing that was actually usable day to day, not just a
scraper running in a terminal.

[2026-05-11 to 2026-05-12] BRANDING
DIRECTION: human gave the visual direction directly (yellow/black,
specific logo).
BUILD: ai applied it across the shell.
RESULT: renamed from a generic working title to the real company name
across the app.

[2026-05-12] FIRST REAL BACKEND
BUILD: ai. driver roster management API, availability submission API with
lockout logic, server middleware and routing set up properly instead of
one flat file.
RESULT: first two real collections in the database, first real API
surface.

---

## what this file is for

Every later file in this log describes a mature system. This is what came
before any of them existed, one page and one API route at a time, in the
first 48 hours. Included so the rest of the log doesn't read like the
portal arrived complete.
