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

[range] MANUAL TRIGGER, NOT AUTO
DIRECTION: human decided triage should run when a staff member asks for
it, not automatically the moment a message arrives.
BUILD: ai gated triage behind a manual button instead of firing on every
inbound message automatically, a direct cost and control decision, not a
technical limitation.

[range] COST TUNING
BUILD: ai trimmed the prompt itself (fewer rules/examples, a tighter
retrieval budget for how much knowledge-base content gets pulled in per
request, quoted email thread history stripped instead of resent in full
each time) after real usage showed the cost per triage was higher than it
needed to be for the actual quality of output.

[range] CUSTOMER PROFILE MATCHING
DIRECTION: human wanted a real profile of who's emailing, not just the
raw message.
BUILD: ai. matches an inbound contact to a company by the vendor
platform's actual account number, not just whichever email address
happened to send the message. Fixed a specific data gap along the way:
one of two contact-role fields on a reservation almost never actually
carries an email address, several places in the code assumed it always
would and silently failed to find a match, fixed by falling back to the
other role's field, which reliably does have one. Conversation history
in the profile view resolves reservations mentioned anywhere in a
person's or company's email history, not just ones directly tied to
their contact record.
RESULT: a persistent profile panel grouped by company, replacing an
earlier floating popup tied to a single address.

[range] REPLY IDENTITY
BUILD: ai made approved replies send under the name of the staff member
who actually clicked approve, not a generic company identity, so a
customer sees who they're really talking to.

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

[range] BUG: hit a hard limit in the AI provider's own API
REPORTED: a real booking attempt failed with an HTTP 400 from the AI
provider itself, not from the vendor platform.
BUILD: ai found the structured-output schema for a single conversation
turn had grown past the provider's own cap on how many nullable
parameters a single tool schema can declare (16). Split the schema down
to stay under the real limit.
NOTE: worth logging on its own because it's a limit of the AI platform
being used to build the feature, not a bug in this codebase's own logic,
the kind of thing you only find by actually hitting it in production.

[range] SESSION IDENTITY BUG
REPORTED: a conversation could lose context partway through, most visible
on multi-turn corrections (someone correcting an earlier detail like an
airport pickup and the correction not sticking).
BUILD: ai found conversation sessions were keyed by chat thread name
alone. Two different people in the same thread, or the same person across
threads, could collide or fragment unpredictably. Rekeyed sessions by the
actual combination of chat space and sender identity.

[range] BOOKING CAPABILITY, EXPANDED OVER SEVERAL SESSIONS
BUILD: ai, incrementally: airport-aware routing (recognizing an airport
pickup/dropoff and handling it differently from a plain address),
capacity-aware vehicle selection (matching requested passenger count to a
vehicle that actually fits, not just the first available), support for
intermediate stops on a single reservation, copying passenger details
from a referenced prior reservation instead of re-asking for the same
information, assigning and clearing a driver by name, and marking a
reservation dispatched as part of the same action as assigning a driver,
since on the vendor's driver-facing app dispatching is a real distinct
action a driver receives, not just a status label change in this portal.
NOTE: driver assignment specifically went through two real bugs before it
was reliable: an early version of driver name search returned zero
results on a full "First Last" query and needed a surname-based fallback,
and once and that fallback existed, an even earlier version of narrowing
it back down to one person is the exact-match bug already logged in the
integrations file, both against the same underlying feature.

[range] DRIVER SUGGESTIONS FROM REAL DATA
DIRECTION: human didn't want the assistant guessing who to suggest for an
open trip.
BUILD: ai wired driver suggestions to real availability and schedule data
instead of any kind of default or guess, so a suggestion is only ever
made when there's real data behind it.

[range] COST VISIBILITY
BUILD: ai added the real per-call dollar cost of each AI-generated reply,
shown alongside the reply itself, so cost isn't an abstract monthly
total, it's visible turn by turn.

[range] SEPARATE APP, VERIFICATION BUGS
DIRECTION: human wanted the staff assistant on its own dedicated chat app,
separate from the existing customer-texting bot, so the two could never
interfere with each other.
BUILD: ai split it into its own app, then had to fix two separate
verification failures before it worked in production: incoming events
were signed by an identity the code wasn't expecting (fixed by accepting
either of the two valid signer identities the platform can actually use,
not just one), and a routing bug where replies were going to a fixed
configured space instead of whatever space the message had actually come
from.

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
