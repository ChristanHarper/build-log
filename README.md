# build log

STATUS: active
FORMAT: chronological log, not a narrative writeup
AUTHOR: Christan Harper
TOOL: Claude Code (Anthropic)
PERIOD: 2026-05-11 to present
SOURCE: real commit history + real work sessions, condensed and sanitized

## what this is

A log of software built on the job, in collaboration with an AI coding tool.
Not a demo. Not a tutorial. A record of what got built, what broke, what I
directed vs what the AI wrote, and what I actually learned doing it.

```
COMMITS (job account, neumannlimo):    1,064 (as of 2026-11-27)
COMMITS (personal account, this one):  140+ across personal-site, a game,
                                        a shop site, ongodnocap, and older
                                        coursework
REPOS:                                 2 active job repos (portal +
                                        internal docs/ops), 1 dormant
                                        sandbox, 4 active personal repos
SPAN:                                  2026-05-11 to present, ongoing
LAST UPDATED:                          2026-11-27
```

## short on time, read these four

```
02-integrations.md        a bug fix that looked done, wasn't, and why
03-ai-features.md         hitting a hard limit in the AI provider's own API
11-trip-audit.md          rules deleted after real usage proved them noise
14-samsara-migration.md   reverse-engineering an undocumented API sequence
```

## what this is not

- Not the real codebase. No real credentials, no customer data, no employee
  data, no pricing, no internal infrastructure detail.
- Not a claim that I wrote all this code alone. I did not. Logged honestly
  below, entry by entry.
- Not polished marketing copy. Logged as it happened.

## employer context

Work logged here was done for a Sacramento ground transportation company
(charter buses, limo service). Company name withheld from individual entries
on purpose. General shape of the business: fleet operator, third-party
dispatch/reservation software, staff of drivers + office personnel, public
marketing site.

## stack, observed

```
backend:    node.js, express
db:         mongodb (atlas)
frontend:   vanilla html/css/js, no build step, no framework
automation: playwright (browser scripting), cron-style scheduled jobs
ai:         anthropic api (claude), used both as a coding tool and as a
            feature embedded in the product itself
external:   third-party reservation/dispatch platform (rest api + browser
            automation where no api existed), google workspace apis,
            sms/voice api, fleet telematics api
```

## index

File numbers are the order this log was written in, not a topic order.
Grouped below by subject instead, for actual navigation.

### the job

| file | covers |
|---|---|
| [`18-foundations.md`](18-foundations.md) | the real origin, first 48 hours, before any system below existed |
| [`01-portal-core.md`](01-portal-core.md) | auth, roles/permissions, roster/driver management, personnel data integrity |
| [`02-integrations.md`](02-integrations.md) | third-party api integration, reverse-engineering undocumented behavior |
| [`03-ai-features.md`](03-ai-features.md) | AI features built into the product itself: inbound triage + staff chat assistant |
| [`04-compliance-forms.md`](04-compliance-forms.md) | regulatory cert tracking, two official forms rebuilt print-accurate |
| [`10-texting-messaging.md`](10-texting-messaging.md) | two-way customer SMS/MMS through an internal chat app |
| [`11-trip-audit.md`](11-trip-audit.md) | rules engine catching data errors, tuned against real false positives |
| [`12-scheduler-timeoff.md`](12-scheduler-timeoff.md) | staff scheduling app, time-off approval flow, several real redesigns |
| [`13-fleet-inspections.md`](13-fleet-inspections.md) | fleet telematics integration, regulatory vehicle inspection tracking |
| [`14-samsara-migration.md`](14-samsara-migration.md) | reverse-engineering a vendor API to migrate years of maintenance history |
| [`15-billing-quote-tools.md`](15-billing-quote-tools.md) | billing detail view, revenue dashboard, quote calculator, spreadsheet functions |
| [`16-dispatch-tools.md`](16-dispatch-tools.md) | dispatch board, a browser extension, a "no data means unknown" bug |
| [`17-directory-contacts.md`](17-directory-contacts.md) | one customer identity unified across every channel |
| [`05-seo-ads.md`](05-seo-ads.md) | technical SEO audit, paid search campaign setup |
| [`06-architecture-viz.md`](06-architecture-viz.md) | internal tool: live system map of every data source feeding the company DB |
| [`19-valet-portal.md`](19-valet-portal.md) | gig-staff shift portal, pay periods, GPS punches, two-way vendor sync |
| [`20-client-portals.md`](20-client-portals.md) | client trip portal, booking portal on the vendor's own login, gmail add-on |
| [`21-shuttle-rfp-demo.md`](21-shuttle-rfp-demo.md) | a working shuttle system built to answer an RFP, two security bugs, not won |
| [`22-hr-platform.md`](22-hr-platform.md) | HR onboarding in legal order, job-role access, employee files |
| [`23-dispatch-pricing.md`](23-dispatch-pricing.md) | dispatch board round two, weekly board, quote calculator, dynamic pricing |
| [`24-ops-reliability.md`](24-ops-reliability.md) | vendor blocks, rate limits, "sent" vs delivered, backups |
| [`25-tours-marketing.md`](25-tours-marketing.md) | second public brand on its own domain, paused on a regulatory question |
| [`26-workbench.md`](26-workbench.md) | dashboard for managing AI sessions, staff requests with an allowlist boundary |
| [`27-seo-location-pages.md`](27-seo-location-pages.md) | city x service pages gated by trip evidence |
| [`07-process.md`](07-process.md) | honest account of how the human/AI split actually worked, session to session |

### not the job

| file | covers |
|---|---|
| [`08-personal-site.md`](08-personal-site.md) | personal site, not job work, included because it's real and ongoing |
| [`28-personal-fall.md`](28-personal-fall.md) | trading bot panel, drum shop site, TV game show, site redesign |
| [`09-ongodnocap.md`](09-ongodnocap.md) | a joke project (parody investment firm) built with real technical discipline anyway |

## how to read the entries

Each entry:

```
[YYYY-MM-DD] TITLE
DIRECTION: <who decided what to build / what to fix>
BUILD: <who wrote the code>
RESULT: <what shipped, what it does>
NOTE: <anything worth flagging, including mistakes>
```

DIRECTION and BUILD are logged separately on purpose. They are not always the
same party.
