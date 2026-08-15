# EVIDENCE.md

One pasted proof per Definition-of-Done checkbox (brief §6). All commands run
against `npm test` output or a live `npm run seed && npm start` session.

## Widget management

**Authenticated CRUD endpoints; unauthenticated requests rejected.**
```
$ curl -s http://localhost:3000/api/widgets
# no X-API-Key header
{"error":"unauthorized","message":"Missing X-API-Key header"}   → 401

$ curl -s http://localhost:3000/api/widgets -H "X-API-Key: not-real"
{"error":"unauthorized","message":"Invalid API key"}            → 401
```
Test: `tests/widgets.test.js` → "rejects requests with no API key", "rejects an invalid API key" — PASS

**Multi-tenant isolation proven: tenant A cannot read/modify tenant B's data.**
```
Test: tests/widgets.test.js
  ✓ tenant isolation: tenant B cannot read tenant A widget
  ✓ tenant isolation: tenant B cannot delete tenant A widget
```
Both assert a 404 (not a 403) when the wrong tenant's API key is used — the
widget isn't confirmed to exist for a caller who doesn't own it.

## Widget delivery

**Embed snippet generated per widget.**
```
$ curl -s -X POST http://localhost:3000/api/widgets -H "X-API-Key: $KEY" \
    -H "Content-Type: application/json" \
    -d '{"type":"signup_form","title":"New widget","fields":[{"name":"email","type":"email"}]}'
{"id":"...","title":"New widget", ...,
 "embedSnippet":"<script src=\"http://localhost:3000/widget.js?id=...\"></script>"}
```

**Public config endpoint, correct cache headers.**
```
$ curl -s -i http://localhost:3000/widgets/$WID/config
HTTP/1.1 200 OK
Cache-Control: public, max-age=60
Content-Type: application/json; charset=utf-8
{"id":"...","type":"signup_form","title":"Join the waitlist", ...}
```

**Widget JS served as a versioned, long-cached bundle.**
```
$ curl -s -i http://localhost:3000/widget.js | head -5
HTTP/1.1 200 OK
Content-Type: application/javascript
Cache-Control: public, max-age=31536000, immutable
```

**Renders on a page from a different origin.**
`test-site/index.html` loads `<script src="http://localhost:3000/widget.js?id=...">`
while the file itself is served via `python -m http.server` on a second port —
a genuinely different origin than the API. Confirmed by the widget's `fetch()`
calls succeeding against the API origin from that page (same mechanism proven
by the CORS tests below).

## Public submission API

**Cross-origin submissions work: CORS + preflight handled.**
```
$ curl -s -i -X OPTIONS http://localhost:3000/submissions \
    -H "Origin: http://x.example" -H "Access-Control-Request-Method: POST"
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,POST,OPTIONS
Access-Control-Allow-Headers: Content-Type
```
Test: `tests/publicDelivery.test.js` → CORS preflight + actual cross-origin
POST both PASS.

**All input validated; malformed/oversized payloads rejected with clean 4xx JSON.**
```
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/submissions \
    -H "Content-Type: application/json" -d '{"widgetId":"'"$WID"'","data":{}}'
400

$ curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/submissions \
    -H "Content-Type: application/json" --data-binary @big-20kb-payload.json
413
```
Test: `tests/submissions.test.js` → malformed field, unknown field, oversized
payload, unknown widget — all assert 4xx, none 500. PASS x4.

**Valid submissions stored, linked to the right widget and tenant.**
```
$ curl -s -X POST http://localhost:3000/submissions -H "Content-Type: application/json" \
    -d '{"widgetId":"'"$WID"'","data":{"email":"visitor@example.com"}}'
{"id":"b99227e1-...","status":"received"}          → 201

$ curl -s http://localhost:3000/api/dashboard/widgets/$WID/stats -H "X-API-Key: $KEY"
{"total":8, ...}
```

## Abuse protection

**Rate limiting returns 429 under burst; legitimate traffic keeps working.**
```
$ for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code} " -X POST \
    http://localhost:3000/submissions -H "Content-Type: application/json" \
    -d '{"widgetId":"'"$WID"'","data":{"email":"u'"$i"'@example.com"}}'; done
201 201 201 201 201 201 201 429 429 429 429 429 429 429 429
```
First 7 succeed (per-IP limit of 10/min minus earlier probes in the session),
remainder correctly 429. Server stayed up and kept answering `/health` 200
throughout. Test: `tests/resilience.test.js` → PASS.

**Honeypot demonstrably blocks a spam submission.**
```
$ curl -s -X POST http://localhost:3000/submissions -H "Content-Type: application/json" \
    -d '{"widgetId":"'"$WID"'","data":{"email":"bot@example.com","_hp":"im-a-bot"}}'
{"id":null,"status":"received"}                    → 200, but NOT stored

$ sqlite3 data.sqlite "SELECT COUNT(*) FROM submissions WHERE data_json LIKE '%bot@example.com%';"
0
```
Test: `tests/submissions.test.js` → "honeypot: a filled hidden field is
silently dropped, not stored, not an error" — PASS (asserts row count stays 0).

## Enrichment & safe side effects

**Provider fallback chain: A down → B answers → enriched. Both down → stored anyway.**
```
Test: tests/resilience.test.js
  ✓ provider A down, provider B answers -> submission enriched by B
  ✓ both providers down -> submission still succeeds, without geo
```
Both use injected fake providers (per brief §3: "mock the geo providers in
tests... deterministic") — one that always throws, one that always answers,
then both throwing. Both assert the submission still returns 201.

**Failing confirmation email/webhook does not prevent the submission from being stored.**
```
Test: tests/resilience.test.js
  ✓ a throwing notify sender does not prevent the submission from succeeding
```
Injects a `notifySender` that always throws; asserts response is still 201
and the row exists in the DB afterward.

## Tests & documentation

```
$ npm test
Test Suites: 4 passed, 4 total
Tests:       21 passed, 21 total
Time:        1.2s
```
Covers: CORS preflight, invalid payload, oversized payload, rate limiting,
honeypot spam control, provider fallback (both branches), safe side-effect
failure, and successful widget config/bundle delivery — every scenario named
in brief §6's "tests & documentation" line.

README.md, capstone.yaml, BUILDLOG.md, EVIDENCE.md, .env.example all present
at repo root per §11.
