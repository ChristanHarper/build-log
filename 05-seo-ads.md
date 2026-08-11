# 05. SEO audit and paid search setup

Marketing/growth work, split across an organic SEO audit and a small paid
search campaign build.

---

[2026-07-07] SEO AUDIT
DIRECTION: human asked for a full technical/content audit of the public
marketing site, why the highest-revenue service category wasn't ranking.
BUILD: ai. Pulled the site's real export data, checked live search results
directly, cross-referenced against what actually ranks for the target
category versus a related category that already ranked. Found the real
cause wasn't thin content or slow pages (both were fine), it was keyword
cannibalization (multiple pages competing for the same term) plus a
missing dedicated landing page for the top-revenue category entirely.
RESULT: written audit, prioritized fix list, before touching anything live.

[2026-07-08] GOOGLE IDENTITY + TAG CLEANUP
DIRECTION: human, wanted analytics/tag hygiene fixed before doing anything
else.
BUILD: ai. Audited every page template directly rather than trusting the
tag manager's own dashboard, found a broken duplicate analytics loader on
some pages and a completely untracked set of pages that had no tag firing
at all. Fixed in a local mirror first, verified in a local preview
environment, backed up the live site, deployed, verified again on the live
origin server directly (not just "looks fine in a browser").
RESULT: exactly one clean analytics tag firing per page, zero duplicates,
zero gaps.

[2026-07-14] SEARCH CONSOLE API ACCESS
DIRECTION: human wanted real search query data inside the internal portal
instead of requiring a manual login to check it.
BUILD: ai wired up API access using an existing service account the portal
already had for a different purpose, rather than provisioning a new one.
RESULT: a trend page inside the internal portal pulling real search
console data on demand.

---

[2026-08 range] PAID SEARCH CAMPAIGN
DIRECTION: human, given a small, explicit ad budget by the business owner,
wanted to actually run a real Google Ads search campaign, walked through
step by step.
BUILD: joint. AI provided the strategy (bid model, keyword match type,
negative keywords, conversion tracking plan) and wrote the actual
conversion-tracking code shipped to the live site; human executed every
click inside Google's own console, screenshot by screenshot, since that
part can't be automated from outside a real authenticated browser session.

CAUGHT DURING SETUP, LOGGED HONESTLY:
- Google defaulted the campaign to worldwide location targeting after a
  location list had already been carefully narrowed down earlier in the
  same setup flow. Caught before publish by reviewing the final summary
  screen line by line instead of trusting the flow had preserved earlier
  input.
- Google's newer AI-driven automation layer was on by default, despite the
  setup wizard's own upsell screens for it having been explicitly skipped.
  It would have let the platform auto-rewrite the ad copy and redirect the
  landing page, both of which had been deliberately hand-written and
  hand-picked. Turned off explicitly, not assumed off just because the
  upsell was declined.
- The advertised "quote request" action had two genuinely different paths
  on the site (a same-page form with no separate confirmation page, and a
  separate third-party booking widget in an iframe). The form path needed
  a client-side event fired on successful submission to be trackable at
  all, since there was no page-load-based signal to hook. The iframe path
  can't be observed from the site's own code at all, so it's tracked only
  as a lower-confidence "clicked through" signal, logged explicitly as
  weaker than the real form-completion signal, not given equal weight.

RESULT: campaign published with corrected location targeting, corrected
automation settings, real conversion tracking on the primary action and a
clearly-labeled secondary signal on the path that can't be fully observed.

---

## what I can say I understand now that I didn't before

- A platform's own setup wizard can silently lose or override earlier
  input in the same flow. Review the actual final summary before
  publishing anything, don't trust that the flow preserved what you set
  three screens ago.
- Skipping an upsell screen for an automated feature is not the same as
  that feature being off. Check the actual setting.
- When a business action has more than one real path a customer can take,
  each path needs its own tracking plan, and a click is not the same
  strength of signal as a completed action. Don't let a weak signal get
  counted the same as a strong one.
