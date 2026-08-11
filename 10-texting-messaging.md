# 10. two-way customer texting through a chat app

Customers text the company's real business line. Staff needed to see and
reply to those texts without leaving the internal chat tool they already
used all day, in both directions, with real conversation continuity.

---

[range] INBOUND
DIRECTION: human wanted an inbound business-line text to show up as a
message in the internal chat tool, not require checking a separate SMS
inbox.
BUILD: ai. webhook subscription to the SMS/voice provider, forwards
inbound texts sent specifically to the business line (an allow-list of
real lines, not everything the provider account touches) into a chat
space. Subscription has to be deleted and recreated (not just updated)
for a re-pointed webhook target to actually take effect, found by testing
against the live provider rather than assuming an update would work.

[range] OUTBOUND
BUILD: ai. staff can `@mention` the chat bot inside a customer's thread
and have that reply sent back out as a real text from the business line.
Signed with the replying staff member's first name, auto-appended, kept
to one line so it doesn't dominate a short text reply.

[range] MMS / MEDIA
BUILD: ai. attempted a richer reply UI first (a button plus a dialog for
composing a reply without typing the mention syntax), built and then
reverted after it proved more fragile than the plain @mention approach in
real use, simpler shipped instead of the more polished version that
didn't hold up. Media handling needed a provider-specific quirk: the
provider's own documented filter for "MMS type" is rejected by the
provider's own subscription endpoint, the working fix subscribes to the
plain SMS stream, which carries MMS content anyway despite the filter
name.

[range] CALLER ID + THREADING
DIRECTION: human wanted an inbound text from an unknown number to show a
real name/company where possible, and a returning customer's texts to
land in the same conversation thread instead of a new one every time.
BUILD: ai. resolves caller ID against the company's own booking history
(a phone number that's booked before is a known customer, even if the
carrier's own caller ID has nothing), threads conversations by an ongoing
session key so a returning customer isn't buried under new threads.

---

## what I can say I understand now that I didn't before

- A richer UI is not automatically the better choice. The dialog/button
  reply flow looked nicer and turned out less reliable in real conditions
  than a plain @mention, and it got reverted rather than kept for its own
  sake.
- Don't trust a webhook "update" to actually re-point a live subscription,
  test it, and if it doesn't take effect, delete and recreate rather than
  assuming the update call did what it claimed.
- A vendor's own documented parameter can be wrong in practice. The MMS
  type filter existing in the docs didn't mean the live endpoint actually
  accepted it, found only by testing against the real API and watching
  what it actually rejected.
