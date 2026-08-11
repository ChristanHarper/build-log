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
COMMITS: 639, real work account, not this portfolio account
REPOS:   2 active (portal + internal docs/ops), 1 dormant sandbox
SPAN:    2026-05-11 to present, still ongoing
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

| file | covers |
|---|---|
| [`01-portal-core.md`](01-portal-core.md) | staff portal bootstrap, auth, roster/driver management |
| [`02-integrations.md`](02-integrations.md) | third-party api integration, reverse-engineering undocumented behavior |
| [`03-ai-features.md`](03-ai-features.md) | AI features built into the product itself (not just used to build it) |
| [`04-compliance-forms.md`](04-compliance-forms.md) | regulatory tracking, generated PDF forms, print-accuracy work |
| [`05-seo-ads.md`](05-seo-ads.md) | technical SEO audit, paid search campaign setup |
| [`06-architecture-viz.md`](06-architecture-viz.md) | internal tool: live system map of every data source feeding the company DB |
| [`07-process.md`](07-process.md) | honest account of how the human/AI split actually worked, session to session |
| [`08-personal-site.md`](08-personal-site.md) | personal site, not job work, included because it's real and ongoing |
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
