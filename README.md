# project_sultan_sdaia


# Awlawiya | أولوية — Ticket Priority Service
 
**Sultan Ayed (Sultan_SDAIA)** · Software Engineering Practices for AI Systems · SDAIA workshop
 
> A small, testable service that suggests a priority for a support ticket. I didn't train a new model. The job was to take a ready-made model and turn it into a service that another system can call, that rejects bad input clearly, and that says honestly when it isn't ready.
 
---
 
## Why this service exists
 
A support team sorting tickets by arrival time can miss the ones that need attention first, and manual triage varies from person to person. This service gives the ticketing system a **consistent first suggestion** (`normal` or `high`). The final decision always stays with the support agent.
 
**Scope:** synthetic data only. The service does not touch a real ticketing system, does not assign or close tickets, and uses no personal data. Passing tests prove the service behaves as specified on training cases. They don't prove the model is accurate or production-ready.
 
---
 
## Day 1 · API — what I did
 
| Step | What I did |
|---|---|
| Setup | Saved my own Drive copy of the workshop notebook (`Awlawiya_Sultan_SDAIA.ipynb`), connected the runtime and ran Setup with `STAGE = 1`. |
| D1.A · Contract | Read `TicketRequest` in `app/main.py` and identified the three fields and their limits. |
| D1.B · Trace | Followed a request from `main.py` → `domain.py` → `model_adapter.py`, and found that `MODEL_PATH` in `settings.py` selects the model artifact. |
| D1.C · Test | Added one new rejection case to `tests/test_api.py`, ran the tests and the demo, and confirmed 200 / 422 / 503. |
 
### The change I made
 
In the marked `tests/test_api.py` cell, I added this case to the list of invalid payloads:
 
```python
{**NORMAL, "followups": 0.5},
```
 
**Why:** `followups` is a *count* of follow-ups, so it must be a whole number. `0.5` follow-ups is meaningless, and the API must reject it with **422** instead of rounding it or scoring it. The existing list already covered a string (`"0"`), so this case adds a different failure type: a number of the right kind but not an integer.
 
I kept the existing 422 assertion as is and didn't modify any other test.
 
---
 
## API contract
 
### Request — `POST /v1/predict`
 
| Field | Type | Allowed values |
|---|---|---|
| `hours_open` | number | 0 – 720 (fractions allowed) |
| `followups` | integer | 0 – 30 (no `0.5`, no `"2"`) |
| `service_interrupted` | boolean | `true` / `false` only (`1` is rejected) |
 
All three fields are required, and extra fields are rejected.
 
### Response
 
| Field | Meaning |
|---|---|
| `priority` | `normal` or `high` |
| `score` | Model output between 0 and 1 (not a real-world confidence) |
| `model_version` | Read from the model artifact (`synthetic-lr-v1`) |
 
**Decision rule:** `score ≥ 0.5 → high`, otherwise `normal`.
 
### Endpoints
 
| Endpoint | Purpose | Expected |
|---|---|---|
| `GET /health` | Is the app alive? | `200`, even if the model is missing |
| `GET /ready` | Is the model loaded? | `200` ready · `503` not ready |
| `POST /v1/predict` | Score a ticket | `200` valid · `422` invalid input · `503` model unavailable |
| `GET /openapi.json` | Machine-readable contract | Matches the fields above |
 
---
 
## Day 1 results
 
**Valid request:**
 
```json
{"hours_open": 2, "followups": 0, "service_interrupted": false}
```
 
**Observed output from the D1.C demo:**
 
```
200 {'priority': 'normal', 'score': 0.004084, 'model_version': 'synthetic-lr-v1'}
422 invalid followups
503 model unavailable
```
 
| Check | Result |
|---|---|
| Valid ticket returns a prediction | ✅ `200` → `normal`, score `0.004084` |
| Invalid input is rejected | ✅ `422` |
| Missing model → `/health` stays up, `/ready` reports it | ✅ `200` / `503` |
| Test suite | ✅ **8 passed** (7 from the starter + my new case) |
 
### What I learned
 
- **Live ≠ ready.** The app can be running (`/health` = 200) while the model is not usable (`/ready` = 503). Returning a made-up priority would hide the failure. Reporting 503 is the honest answer.
- **Keep the rule out of HTTP.** The `0.5` threshold lives in `app/domain.py`, not in the route. That's why it can be unit-tested with a fake score (`0.499 → normal`, `0.5 → high`) without starting a server or loading the model.
- **Validate before scoring.** Bad input never reaches the model. The contract rejects it first with a clear 422.
 
---
 
## How to rerun
 
1. Open `notebooks/Awlawiya.ipynb` in Colab (or my Drive copy).
2. Keep `STAGE = 1` and run Setup.
3. Run sections **D1.A → D1.C** in order.
4. Expected: `8 passed`, followed by the `200 / 422 / 503` demo lines above.
 
---
 
## Evidence
 
| Item | Link |
|---|---|
| Repository | <!-- add link --> |
| Working branch | `workshop/sultan_sdaia` |
| Day 1 commit (`Day 1: complete model API`) | <!-- add commit link + SHA --> |
| Matching green Actions run | <!-- add run link --> |
 
---
 
## Progress
 
| Day | Status |
|---|---|
| Day 1 · API | ✅ Done in Colab · ⏳ GitHub commit and Actions run pending |
| Day 2 · Container | ⬜ Next |
| Day 3 · Release | ⬜ |
 
