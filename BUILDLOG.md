# BUILDLOG.md

Honest log of where AI (Claude) helped, where it was wrong, and what changed.
Per the ground rules in §3 of the capstone brief: "The AI wrote it" is not an
answer at the demo — this log is what makes the difference explainable.

## What AI did

- Generated the full first pass of every layer: DB schema, repositories,
  services, routes, the embed bundle, and the test suite, from the capstone
  brief's spec directly (widget CRUD, embed snippet, cached delivery, public
  submission endpoint, rate limiting, honeypot, geo fallback chain, safe
  side-effect, dashboard).
- Chose SQLite via `better-sqlite3` over the Postgres+Docker option in the
  brief's stack table — the brief explicitly allows "SQLite to start," and it
  keeps `npm test` fast and dependency-free for anyone cloning the repo.
- Chose a simple per-tenant API-key header over JWT/session auth. The brief's
  grading focus for this capstone is tenant isolation and boundary validation,
  not auth architecture, so the simpler mechanism was picked deliberately —
  not because a fuller auth system wasn't considered.

## Where AI got it wrong the first time (and what changed)

1. **Oversized payload returned a 500, not a 4xx.** Express's own
   `body-parser` middleware throws a `PayloadTooLargeError` on `express.json({limit})`
   *before* any route or custom validator ever runs, so the app's original
   generic error handler caught it as an unrecognized error and returned 500.
   Fixed by checking `err.type === 'entity.too.large'` in the central error
   handler and returning 413 explicitly. Confirmed via a live curl probe with
   a 20KB honeypot value, not just the unit test.

2. **Background server processes don't persist between tool calls in this
   build environment** — an artifact of the sandbox, not the app. Every
   `curl` probe against a `nohup`'d server died with connection refused
   because the server process was torn down between commands. Fixed by
   running the seed step and every acceptance probe from §12 of the brief in
   a single shell session so the server stays alive for the whole sequence.
   This isn't an app bug, but it's recorded here because it's exactly the
   kind of "looked right, wasn't" moment the log is meant to catch.

3. **Honeypot response shape.** First draft returned a distinguishable status
   for the honeypot path. Changed to return the same 200 `{status: "received"}`
   shape a real success gets — a bot filling the honeypot shouldn't be able to
   tell its submission was rejected, which is the actual point of a honeypot.

## What a human (you) should still verify before treating this as finished

- Read every file in `src/` — this log doesn't replace understanding the code.
- The rate limiter is in-memory (per §7's realistic scope for a $0, no-hosting
  capstone) — it resets on restart and doesn't share state across multiple
  server instances. Fine for this capstone's scope; would need a shared store
  (e.g. Redis) for a real multi-instance deployment.
- Geo providers are called for real, unmocked traffic only during manual dev;
  tests inject deterministic fake providers per the brief's explicit
  instruction in §3's constraints section.
