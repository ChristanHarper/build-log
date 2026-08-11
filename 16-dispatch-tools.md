# 16. dispatch board and a browser extension

Two related tools for actually assigning drivers to trips: an in-portal
dispatch board, and a browser extension for a different, faster workflow
some staff preferred.

---

[range] DISPATCH BOARD
BUILD: ai. first version was a trip-centric layout with drag-and-drop
driver assignment. Replaced not long after with click-to-assign instead,
based on how staff actually used it. Real vendor data shapes caused two
early crashes, caught and fixed fast: a passenger field that wasn't always
a plain string (guarded before calling a string method on it that assumed
it always was), and a routing field that could arrive as an array in a
shape the code didn't expect yet.

[range] DRIVER RANKING
DIRECTION: human noticed the driver list wasn't actually reflecting who
was really available.
BUILD: ai. earlier logic defaulted a driver to "available" whenever an
availability lookup came back empty, which reads as a confident, wrong
answer instead of an honest "unknown." Rebuilt as a single ranked list by
real fit (schedule conflicts, license/endorsement restrictions like
air-brake, vendor-vs-manual source) instead of sorting into buckets, and
gave "no data" its own visible state instead of letting it silently mean
"free to book."

[range] SECURITY
BUILD: ai gated personnel and dispatch routes that had been reachable
without the right role, and stopped an error handler from leaking
internal error detail back to the client.

---

## browser extension

DIRECTION: human wanted a faster path for a specific dispatch workflow,
outside the main portal page.
BUILD: ai. a real Chrome extension calling the portal's own API, needed
its own auth story since it isn't a logged-in browser session, built on a
long-lived integration token instead of reusing session cookies. Needed
CORS opened specifically for the extension's origin, and the token
upgraded to an admin-equivalent role at the middleware level once it
became clear a lower-privilege token couldn't do everything the extension
needed to do.

---

## what I can say I understand now that I didn't before

- "No data" defaulting to a positive, permissive answer ("available",
  in this case) is a specific, recurring bug shape, not a one-off. It
  shows up anywhere a lookup can come back empty and the code treats empty
  as a green light instead of an unknown. Worth checking for deliberately
  any time a status field is computed from a lookup.
- A drag-and-drop interaction is not automatically the right one just
  because it's common on task boards, click-to-assign replaced it here
  based on how people actually used the page, not on general UI
  convention.
- A non-browser client (an extension, a script, anything without a normal
  login session) needs its own deliberate auth model, not a workaround
  bolted onto session-cookie auth built for a browser.
