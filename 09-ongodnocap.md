# 09. ongodnocap (this one's a joke, logged straight anyway)

Real premise: one friend rents a room to another. The site presents this as
a formal private investment firm, full institutional finance register,
entirely straight-faced. The only joke is the subject matter being this
overdressed. Included because the underlying build is real work, even
though the concept is not serious.

---

[2026-08-04] INIT
DIRECTION: human, wanted the bit committed to fully: filing-reference strip
on every page, a fund fact sheet, a schedule-of-holdings table, multi
column legal disclosures in the footer, all copy written in real
institutional register.
BUILD: ai. static site (GitHub Pages), live ledger on Firebase Firestore
so an admin confirming a payment on their phone updates the other party's
view in real time, no refresh needed.

[range] RENAME
"Capital Investments" renamed to "Capital Solutions" everywhere it
appeared, mid-build.

[range] REALISM PASS
DIRECTION: human wanted nav/footer link density to match a real
investment firm's site.
BUILD: ai expanded nav (About, Insights) and footer (Company, Insights,
Access, Privacy/Terms/Form ADV/Cookie Policy), most links pointing to a
page that explains the joke outright. Added an SVG distribution-history
chart with a hover crosshair and tooltip for visual credibility, instead
of the more obvious route of fabricating fake team photos. One footer
link ("Research") is not fake, it goes to a deadpan internal report about
an unexplained recurring noise in the office.

---

## documented on purpose, in the repo's own README

- Password gates on the admin/tenant views are a courtesy lock, not real
  auth. Firestore's actual security rule only checks that a visitor is
  anonymously signed in, which happens automatically for anyone who loads
  the page, it does not distinguish admin from tenant. Someone opening dev
  tools could write to the ledger directly. Fine for two friends, said
  plainly in the README that it would not be fine for anything that
  actually needed to be secure.
- The Firebase config object in the client code contains an API key. Noted
  explicitly that this is normal for a Firebase web app and is not itself
  a secret, the security rules are what actually gate access, not the key.

## what I can say I understand now that I didn't before

- A project doesn't have to be serious to be built with real technical
  discipline. Real-time sync, an honest security-limitations section in
  the README, and a genuine design system all still apply even when the
  premise is a joke between two friends.
- Writing down exactly what a security shortcut does and does not protect
  against, in plain language, is worth doing even on a project with
  nothing real at stake, it's the same habit that matters when something
  actually is at stake.
