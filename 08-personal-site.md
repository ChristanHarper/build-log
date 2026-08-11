# 08. personal site

Own site, own domain, running since 2025-06-11. Not job work. Included here
because it's real, ongoing, and not confidential.

---

[2025-06-11] INIT
DIRECTION: human. basic Jekyll-based GitHub Pages site, custom domain
configured.
BUILD: mixed, early history is mostly direct edits, not logged in detail
here.

[range] REBUILD
DIRECTION: human wanted a distinct visual identity, not a template.
BUILD: ai. canvas-rendered animated entry screen (scrambling character
grid, click to enter), consistent glitch/terminal aesthetic across every
page afterward (monospace type, a fixed neon color set, custom scrollbar
styling), applied by hand to each page rather than a shared framework.

[range] WRITING PAGE
DIRECTION: human added a writing section, then reframed it: not his own
writing, a curated list of other people's writing he likes, with an author
field per entry.
BUILD: ai implemented both the original and the reframe.
NOTE: logged because it's a real example of direction changing after
seeing the first version live, not a plan that was right the first time.

[range] "obol": PERSONAL FINANCE TRACKER
DIRECTION: human wanted a bill/debt/cash-flow planner for personal use,
matching the site's existing look, usable day to day from a phone.
BUILD: ai. mobile-first layout for daily use, a separate desktop layout
for bulk edits, state synced to Firebase Firestore behind the site's
existing auth gate so it's usable across devices without any financial
figures sitting in the page source itself.
RESULT: replaced an earlier draft version of the same idea.

---

## what I can say I understand now that I didn't before

- A personal project doesn't need less design discipline than a work
  project, applying one consistent visual system across every page by hand
  is real, deliberate effort, not an accident of using a template.
- Keeping real personal data (in this case, my own finances) out of the
  page source and behind a real synced backend instead of local storage or
  a static file is the same discipline as keeping company data out of a
  public repo. Same principle, different stakes.
