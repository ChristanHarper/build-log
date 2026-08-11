# 12. scheduler and time off

Staff scheduling app: a week/day/month grid, time-off requests with a real
approval flow, manager mode. One of the most iterated-on pages in the whole
portal, rebuilt several times as real usage surfaced real problems.

---

[range] BUILD
BUILD: ai. Office Scheduler API and routes, then a full time-off request
system (multiple chunks, not one commit) with approve/deny, a private
view (managers/admins only, not visible portal-wide), a delete path, and
a dedicated "Schedule Editors" permission list separate from who approves
time off.

[range] MANAGER MODE
DIRECTION: human wanted less friction for the specific people who approve
time off day to day.
BUILD: ai replaced a manual manager login button with auto-unlocked
manager mode specifically for whoever's on the time-off-approvers list,
gated by a manager password field rather than the general portal login.

[range] MOBILE REDESIGN, more than once
BUILD: ai. First mobile pass used a 14-column grid that didn't fit a phone
screen at all, caused horizontal scroll problems that took several
follow-up fixes. Replaced entirely with vertical day cards for mobile
instead of trying to fix the grid approach. Later redesigned again into
explicit Week/Day/Month/Settings tabs, with "week view starts from today"
and a prominent "working right now" highlight added after that.
NOTE: the first mobile approach (shrink the desktop grid) is included here
as a real example of an approach that had to be abandoned rather than
patched, not iterated into working.

[range] ACCESSIBILITY / CONTRAST
BUILD: ai. Status colors initially used colored text on colored badge
backgrounds, which failed contrast checks on some color pairs. Fixed with
a real WCAG relative-luminance calculation to decide black-or-white text
per badge color, rather than a fixed light/dark rule that only worked for
some colors and silently failed on green and orange specifically.

[range] SCHEDULING LOGIC
BUILD: ai added handling for shifts that cross midnight (a shift starting
one calendar day and ending the next needs to show correctly on both
day's grid cells, including when someone is scheduled again the next day
right after an overnight shift ends), and a "Driving" on-duty status
distinct from a normal shift.
RESULT: staff list grouped by manager-configurable order instead of a
fixed department grouping, disabled accounts correctly excluded from the
active staff list (an earlier version kept showing a disabled account
here, since nothing had told the scheduler that account disabling was
a thing it needed to filter on).

---

## what I can say I understand now that I didn't before

- Fixing a mobile layout by shrinking the desktop version rarely works
  past the first couple of fixes. Rebuilding the mobile view as its own
  layout, once that became clear, cost less than continuing to patch the
  grid approach.
- A fixed light-or-dark text rule for colored backgrounds will pass for
  most colors and silently fail for a couple of specific ones. Calculating
  actual relative luminance is the correct fix, not a bigger lookup table
  of exceptions.
- When a feature elsewhere in the app (disabling an account) gets added,
  every other feature that maintains its own "who's active" list needs to
  be checked, it doesn't happen automatically just because one central
  flag changed.
