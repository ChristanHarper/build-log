# 06. internal tool: live architecture map

An internal-only page inside the staff portal. Shows every external system
feeding data into the company database as a node map, click a node, see
what it is, how it was built, and whether it's currently syncing correctly.

---

[2026-08-05] BUILD
DIRECTION: human wanted a visual map of every external data source instead
of that knowledge living only in scattered docs and in people's heads.
Provided an initial spec drafted with a different AI tool as a starting
point.
BUILD: ai reviewed the provided spec against the portal's own actual
architecture and deliberately did not build it as specified. Two decisions
logged explicitly rather than silently deviated:

1. The spec called for a React-based graph library. The rest of the portal
   is intentionally plain HTML/CSS/JS with no build step, an existing
   architectural decision from earlier in the project. Introducing a
   framework and a build pipeline for one page was rejected in favor of a
   custom canvas: pan, zoom, drag, and rotatable connector points, built
   without a graph library.

2. The spec called for storing each node's live status as a field that
   gets overwritten on every sync. Built instead as an append-only event
   log, where current status is computed at request time from the event
   history. Overwriting a status field loses history, an event log doesn't.

RESULT: shipped, live inside the portal. Real sync jobs write real events
that the map reflects, not sample/demo data.

DIRECTION, same session: reviewed the full draft spec (larger than what got
built) and explicitly triaged it down: kept database-backed state, real
event-driven status, a broken/error display state, an honest "not
monitored yet" state (rather than a fake green status for a source with no
health check wired up), export to markdown/JSON, and instrumented one real
data source end to end as a pilot. Deliberately deferred: a
draft/publish workflow, extra permission roles, a websocket-based live push
(a 45-second poll was judged sufficient for roughly ten nodes), an
incident-management module, and a few other larger-scope items, each
logged with the reason it wasn't worth building yet at this scale.

---

## what I can say I understand now that I didn't before

- A bigger, more polished-looking spec is not automatically the right one
  to build. Scoping a plan down to what the actual system needs right now,
  with the reasoning written down, is real engineering judgment, not just
  "doing less work."
- An honest "not monitored" state is more useful than a default status
  that looks healthy by accident. Absence of a health check should never
  quietly render as "everything's fine."
- Storing current state as an overwritable field throws away history for
  free. An append-only event log costs a little more to query but keeps
  the option open for anything built on top of it later (a changelog view,
  an alert on repeated failures) without a schema change.
