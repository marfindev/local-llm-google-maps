# Local LLM Google Maps Assistant

A code-test implementation that runs a local LLM, understands natural-language
requests such as “find a quiet coffee shop near me,” searches verified places,
renders them on an embedded Google map, and provides Google Maps directions.

## Selected stack

- Python 3.12
- FastAPI backend
- Ollama local inference
- `qwen2.5:3b` as the default lightweight model
- Google Places API (New), Text Search
- Google Maps JavaScript API
- Plain HTML/CSS/JavaScript frontend
- Pytest with mocked upstream APIs, Ruff for lint and formatting
- GitHub Actions CI (lint, compile, tests, secret scan)

Open WebUI is not required for the core solution because the custom frontend
needs a first-class map renderer. It can still be connected to the same Ollama
instance for model inspection.

## Assumptions

- The evaluator runs the demo on one machine.
- The user grants browser geolocation permission only when using “near me.”
- Google Cloud account creation, identity verification, payment verification,
  billing activation, key creation, and quota configuration are performed by
  the candidate in their own account.
- The application is a code-test demo, not a production recommendation engine.
- Ratings and place data come from Google Places; the LLM does not invent them.
- A single backend process is assumed, so the throttle and the response cache
  live in memory. Multiple instances would need Redis or a gateway; this is
  called out in [SECURITY.md](SECURITY.md) rather than built.
- A 300-second cache window is treated as acceptable staleness for places,
  since names, addresses, and coordinates rarely change within minutes.
- The Content-Security-Policy follows Google's documented host list for the Maps
  JavaScript API. It is asserted by a test but can only be confirmed in a
  browser with a live browser key.

## 1. Install Ollama and the model

Install Ollama from:

https://ollama.com/download

Then:

```bash
ollama pull qwen2.5:3b
ollama serve
```

On macOS, the Ollama desktop application normally starts the service
automatically. Native Ollama is preferred on Apple Silicon so it can use Metal.

Optional Open WebUI:

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart unless-stopped \
  ghcr.io/open-webui/open-webui:main
```

For a reviewed submission, replace `main` with a tested release tag or digest.

## 2. Create the Google Cloud setup

The candidate must perform account and billing registration because it requires
their identity, payment method, and acceptance of Google terms.

1. Create a dedicated Google Cloud project.
2. Link an eligible billing account.
3. Enable:
   - Places API (New)
   - Maps JavaScript API
4. Create **two different API keys**.

### Server key

- API restriction: Places API (New) only.
- Production application restriction: backend egress IP.
- For a local-only test, use it temporarily without an application restriction,
  keep quotas low, do not share it, and delete or tighten it immediately after
  the review.

### Browser key

- API restriction: Maps JavaScript API only.
- Website restriction:
  - `http://localhost:8000/*`
  - `http://127.0.0.1:8000/*`
  - Exact deployed HTTPS domain, when applicable.

The browser key is visible in the browser by design. It must be protected with
referrer and API restrictions. The server key must never be shipped to the
browser.

### Cost controls

- Start with conservative per-minute and daily quota limits.
- Create billing budget alerts.
- Review the Google Maps usage dashboard.
- This project requests at most eight results and uses a minimal Places field
  mask, because both the result count and the requested fields affect billing.
- Identical searches are answered from an in-process TTL cache (default 300 s)
  rather than being billed again.
- A question that is not a place search never reaches Google at all.
- Retries are bounded and never applied to a 4xx, so an exhausted quota is not
  amplified into more billed requests.

See [SECURITY.md](SECURITY.md) for the full list.

Since March 1, 2025, Google Maps Platform uses per-SKU monthly free usage caps
instead of the old recurring $200 monthly credit. Eligible new Google Cloud
customers may also receive a separate $300 Welcome credit for 90 days.

## 3. Configure the application

```bash
cp .env.example .env
```

Add the two keys:

```dotenv
GOOGLE_MAPS_SERVER_API_KEY=your_server_key
GOOGLE_MAPS_BROWSER_API_KEY=your_browser_key
```

## 4. Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

`requirements.txt` holds the runtime dependencies that ship in the container.
`requirements-dev.txt` adds Pytest and Ruff for local work and CI.

Open:

```text
http://localhost:8000
```

API documentation in development:

```text
http://localhost:8000/docs
```

## 5. Test prompts

- `Find a quiet coffee shop near me`
- `Where can I eat halal ramen in South Jakarta?`
- `Show family-friendly places to visit in Bandung`
- `Find a coworking space around Bintaro`
- `What is a transformer?` — should return a normal non-map response

Repeat one of the place prompts verbatim: the second answer is served from the
cache, so the Google Cloud metrics page shows one Places request, not two.

Switch **Response language** to Bahasa Indonesia and repeat a prompt to see the
model reply in Indonesian with `languageCode=id` passed to Places.

## 6. Run tests and checks

```bash
make check
```

Equivalent commands:

```bash
ruff check .
ruff format --check .
python -m compileall -q app
pytest
```

Tests mock Ollama and Google Places, so they do not consume API quota and need
no keys. The same commands run in GitHub Actions on every push, together with a
job that fails the build if a `.env` file is tracked or a Google API key literal
is committed.

What the suite covers beyond the happy path:

- request-size cap by header *and* by streamed body (chunked bypass attempt)
- throttle returning 429 with `Retry-After`, and keeping security headers
- `X-Forwarded-For` failing to bypass the throttle
- CSP containing the directives the Maps JavaScript API needs
- a non-place question never calling Places
- upstream failures mapping to 502/503 without leaking the upstream body
- the server key never appearing in any response
- cache hits, jitter tolerance, and 4xx not being retried

## 7. Docker option

Keep native Ollama running, then:

```bash
docker compose up --build
```

The container connects to Ollama through `host.docker.internal`.

## API contract

### `POST /api/chat`

Request:

```json
{
  "prompt": "Find a quiet coffee shop near me",
  "latitude": -6.2607,
  "longitude": 106.7816,
  "locale": "en"
}
```

Response:

```json
{
  "assistant_text": "I will look for quiet coffee shops nearby.",
  "is_place_search": true,
  "query_used": "quiet coffee shop",
  "places": [
    {
      "place_id": "example",
      "name": "Example Coffee",
      "address": "Example address",
      "latitude": -6.26,
      "longitude": 106.78,
      "rating": 4.6,
      "user_rating_count": 120,
      "category": "Coffee shop",
      "google_maps_url": "https://...",
      "directions_url": "https://..."
    }
  ]
}
```

## Screenshots

Add these before submitting; they are the fastest way for a reviewer to see the
result without installing anything.

| File | Shows |
| --- | --- |
| `docs/screenshots/search-results.png` | A place prompt with cards and markers |
| `docs/screenshots/non-place-answer.png` | A non-place question, no map |
| `docs/screenshots/api-key-restrictions.png` | Both keys' restrictions, values blurred |
| `docs/screenshots/quota-and-budget.png` | Per-API quota limits and budget alert |

## Evaluation points demonstrated

- Local model inference with structured output.
- LLM output is validated rather than trusted.
- Google Places server key is backend-only; a test asserts it never appears in a
  response body.
- Separate restricted key for browser map rendering.
- Minimal field mask, bounded result count, and `pageSize` clamped in code.
- Response caching and bounded, 4xx-aware retries keep billed calls down.
- Input validation, request-size cap enforced on both the header and the
  streamed body, host restrictions, CORS, a Maps-compatible CSP, and rate
  limiting that ignores spoofable forwarding headers.
- No user coordinates or credentials are sent to the LLM.
- Standard Google Maps URLs provide directions and open-in-app behavior.
- Mocked unit/API tests do not consume Maps quota; CI also blocks committed keys.
- Clear assumptions, architecture, security notes, and reproducible workflow.

## Suggested Git workflow for submission

Before the first commit, confirm the working tree carries no secrets:

```bash
git init
git add -A
git status --short          # .env must NOT be listed
git grep -nE 'AIza[0-9A-Za-z_-]{35}'   # must print nothing
```

Then commit in reviewable steps rather than one bulk commit, since the workflow
itself is being assessed:

```bash
git checkout -b feature/local-llm-maps
git commit -m "chore: project scaffolding, settings, and tooling"
git commit -m "feat: local Ollama intent parsing with schema validation"
git commit -m "feat: Places API (New) search with restricted server key"
git commit -m "feat: embedded map, place cards, and directions links"
git commit -m "feat: rate limit, size cap, CSP, and response caching"
git commit -m "test: cover security, cost controls, and failure mapping"
git commit -m "docs: architecture, security notes, and setup"
git remote add origin <repository-url>
git push -u origin feature/local-llm-maps
```

Create a Pull Request with:

**Title**

```text
feat: local LLM places assistant with embedded Google Maps
```

**Description**

```text
## Summary
- Adds a FastAPI orchestration API
- Uses Ollama structured output for place-search intent
- Uses Places API (New) with a backend-only restricted key
- Renders verified locations and directions in Google Maps
- Adds rate limits, validation, security headers, tests, and documentation

## Security
- Separate browser and server keys
- Minimal Places field mask and result cap
- No keys or coordinates are sent to the LLM
- `.env` excluded from Git and Docker context; CI blocks committed keys

## Cost controls
- TTL cache on identical searches
- Retries bounded and never applied to a 4xx
- Non-place questions never reach Google

## Verification
- CI green: `ruff check`, `ruff format --check`, `compileall`, `pytest`
- Manual prompts tested with and without geolocation
- Browser console checked for CSP violations with the map rendered
```

## Demo checklist

1. Show `ollama list`.
2. Show the local Ollama process or desktop status.
3. Show the restricted browser key and restricted server key in Google Cloud,
   without exposing key values.
4. Show quota and budget configuration.
5. Run `make check`.
6. Open the application.
7. Search without location.
8. Search “near me” and grant location permission.
9. Click a marker.
10. Open a place in Google Maps.
11. Open Directions.
12. Show that a non-place question does not call Places.
13. Repeat an identical search and show the Google metrics counter not moving.
14. Show network requests and confirm the server key never appears.
15. Show the browser console with no CSP violation while the map is rendered.
16. Show repository history, the green CI run, and the Pull Request.
