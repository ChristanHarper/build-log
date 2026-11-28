# 26. workbench: a dashboard for working with the AI itself

By November the bottleneck was keeping track of what was in flight across
dozens of AI sessions, not writing code.

---

[2026-11-22] LEDGER
BUILD: ai. a local dashboard indexing every chat by project, plus one
open-loops ledger as the single home for "still waiting on" items. Start-
and end-of-day routines read and write it.

[2026-11-23] STAFF REQUESTS
DIRECTION: staff should be able to ask for changes directly.
BUILD: ai. a request page inside the portal feeding the workbench.
Requester sessions get read-only file tools on an allowlist, a read-guard
hook as the real gate, and no network tools. Three security review passes
in one day. Deploy button with a global lock, credentials never in the
environment.

[2026-11-23] EDITOR + TERMINAL
BUILD: ai. in-browser editor, terminal and command palette, self-hosted
under a content security policy.

[2026-11-24] LIVE DATA, READ-ONLY
BUILD: ai. staff requests can read live data as the person asking, via
read-only logins with their own signing key. Old-style read-only tokens
are refused, not upgraded.

---

## what I understand now

- An AI that takes requests from other people needs the same permission
  model as any other user. The allowlist is the security boundary. The
  prompt is not.
