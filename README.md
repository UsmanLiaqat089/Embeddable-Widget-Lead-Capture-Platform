# FlyRank Capstone — Embeddable Widget & Lead-Capture Platform

Backend Track capstone: a platform that lets a customer define a widget, hand
visitors one line of `<script>`, and safely accept whatever the public
internet submits back — validated, spam-filtered, enriched, and dashboarded.

## Architecture

```
Widget Owner (authenticated, X-API-Key)
  └─► Widget Management API ─► Widget DB (tenant-isolated) ─► embed snippet

Customer Website (any origin)
  └─ <script src="/widget.js?id=123">
       └─► GET /widgets/:id/config   (public · cached 60s · CORS: *)
       └─► render widget in the page

Website Visitor
  └─► POST /submissions              (public · CORS: * · rate-limited)
        ├─► validate against widget's field schema  — bad payload → 4xx, never 500
        ├─► honeypot check                          — bot? → 200 "received", nothing stored
        ├─► rate limit (per-IP + per-widget)         — burst? → 429, service stays up
        ├─► geo enrichment: provider A → (fail) → provider B → (fail) → store anyway
        ├─► store submission (tenant + widget linked)
        └─► notify side effect (email/webhook)       — its failure never blocks the response

Widget Owner (authenticated)
  └─► Dashboard API ◄── submissions, per-day counts, per-country breakdown
```

Layering: `routes/` (HTTP only) → `services/` (business logic + orchestration)
→ `repositories/` (SQL, tenant-scoped by construction) → `db/` (schema). Swap
SQLite for Postgres, or either geo provider, by changing one file — no route
or service code touches SQL or `fetch` directly outside their own layer.

## Setup (clean machine)

```bash
npm install
cp .env.example .env
npm run seed        # creates a demo tenant + widget, prints the API key + widget ID
npm start            # http://localhost:3000
```

Then open `test-site/index.html` on a **second local port** — e.g.
`npx serve test-site` or `python3 -m http.server 8080 --directory test-site` —
and edit its `<script src="...?id=...">` to the widget ID `npm run seed` printed.
That second port is a genuinely different origin than the API, which is what
proves the cross-origin path actually works.

## Tests

```bash
npm test
```
21 tests across 4 suites: widget CRUD + auth + tenant isolation, public
delivery + CORS + cache headers, submission validation + honeypot, and
resilience (rate limiting, geo fallback chain, safe side-effect failure).
Geo providers and the notify sender are injected fakes in tests — deterministic,
no network calls — per the brief's own instruction to mock providers in tests
and use the real free APIs only for manual dev.

## API surface

**Admin (authenticated — header `X-API-Key: <tenant key>`)**
| Method | Path | |
|---|---|---|
| POST | `/api/widgets` | create a widget, returns embed snippet |
| GET | `/api/widgets` | list this tenant's widgets |
| GET | `/api/widgets/:id` | get one (404 if not this tenant's) |
| PUT | `/api/widgets/:id` | update |
| DELETE | `/api/widgets/:id` | delete |
| GET | `/api/dashboard/widgets/:id/submissions` | paginated submissions |
| GET | `/api/dashboard/widgets/:id/stats` | total, by-day, by-country |
| GET | `/api/dashboard/stats` | totals across all of this tenant's widgets |

**Public (no auth, CORS open, rate-limited)**
| Method | Path | |
|---|---|---|
| GET | `/widgets/:id/config` | widget config, `Cache-Control: max-age=60` |
| GET | `/widget.js?id=...` | the embed bundle, `Cache-Control: immutable` |
| POST | `/submissions` | `{ widgetId, data: { ...fields, _hp } }` |

## Honest limitations

- **Rate limiting is in-memory.** Fine for this capstone's single-process,
  no-hosting scope (§7 of the brief); it resets on restart and wouldn't share
  state across multiple instances in a real multi-server deployment.
- **Auth is a static per-tenant API key**, not JWT/sessions/OAuth. Deliberate:
  the graded surface here is tenant isolation and boundary validation, not
  auth architecture (see BUILDLOG.md).
- **Email/webhook side effect is a `console.log`**, per the $0 stack — what's
  graded is that its failure never blocks a successful submission, which the
  tests exercise directly with a sender that always throws.
- **Widget UI is intentionally minimal** (plain form, no styling system) —
  per §7, the grade lives in the backend.

See `EVIDENCE.md` for a pasted proof of every Definition-of-Done checkbox and
`BUILDLOG.md` for where AI-assisted building went wrong the first time and
what changed.
