# 03. AI features built into the product

Two separate features. Not the coding assistant, the product itself talking
to customers and staff.

---

## feature: inbound contact triage

[2026-07-20] LAYERED KNOWLEDGE SYSTEM
DIRECTION: human, wanted every inbound customer email/text/web-form message
triaged automatically, drafted a response, but never sent without a human
approving it first. Explicit requirement: never invent a policy or a fact
the AI wasn't given.
BUILD: ai. built a markdown-based knowledge base the model reads from at
request time (business facts, policies, an explicit list of what to never
claim), plus a guardrail layer that checks the model's own output for
injected instructions hidden inside a customer's message before acting on
anything.
RESULT: propose-then-approve pipeline. Nothing goes to a real customer
without a human clicking approve.
NOTE: two of the knowledge files are deliberately written to admit open
gaps ("we don't have policy X yet") rather than let the model guess. Tested
for this directly, a test exists specifically checking the model doesn't
fabricate a confident-sounding answer when the source doc says "unknown."

---

## feature: staff chat assistant

[2026-07-23] LAUNCH
DIRECTION: human wanted staff able to create/edit reservations by typing a
request into a chat app, in plain language, with a confirmation step before
anything actually books.
BUILD: ai. propose/confirm/execute state machine, one AI call per turn,
deterministic code (not another AI call) handles the yes/no confirmation
parsing so a reply like "yes but change the time" doesn't get misread as a
plain confirmation.
RESULT: shipped, in active use.

[2026-07-30] BUG: infinite disambiguation loop
REPORTED: asking for a driver by name when two staff share a first name
sent the assistant into a loop, never actually resolving which one was
meant even after the person answered.
BUILD: root cause was that the disambiguation reply from the user was never
actually being checked against the two candidates shown, it just re-asked
the same AI call fresh each turn. Fixed by resolving the reply
deterministically (phone number match or a first name unique to one
candidate) before falling through to another AI call.
RESULT: fixed, and this is the same fix that led to finding the exact-match
driver bug logged in 02.

[2026-08-04] FEATURE: read attached files
DIRECTION: human wanted the assistant able to read a photo or PDF someone
attached in the chat, not just text.
BUILD: ai. found the file-download call was silently failing (wrong URL,
missing a path segment that only showed up by reading the underlying SDK's
own generated code, not the public docs). Also found the platform always
reports a generic binary content type regardless of the real file type, so
classification has to sniff the actual file header bytes instead of
trusting the reported type.
RESULT: assistant can read photos and PDFs attached in a chat message.
NOTE: this failure had been happening silently before this, with no log
output anywhere, only found because a log line got added specifically to
catch it.

---

## what I can say I understand now that I didn't before

- "Propose, then require explicit human approval" is a real design pattern
  for giving an AI feature the ability to act, not just talk, without
  giving it unsupervised authority over real data or real customer
  communication.
- A knowledge base for an AI feature should be tested the same way code is
  tested, including a test that specifically checks it doesn't make things
  up when it doesn't know something.
- Parsing a yes/no confirmation with another AI call is worse than plain
  deterministic string matching for that specific job. Save the AI call for
  the part that actually needs judgment.
