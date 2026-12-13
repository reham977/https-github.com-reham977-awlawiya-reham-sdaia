# Awlawiya | Ticket Priority Service

A small production-style model service built during the Awlawiya AI Software Engineering Workshop.

## What this service does

A fictional support team needs a consistent priority suggestion for incoming tickets. The service receives a synthetic ticket and returns a suggested priority: `normal` or `high`.

- **Inputs:** `hours_open` (0 to 720, can be fractional), `followups` (whole number, 0 to 30), and `service_interrupted` (true or false).
- **Output:** `priority`, a score between 0 and 1, and the `model_version`.

The score comes from a small logistic model fitted on synthetic data. It is not a calibrated confidence. The service only suggests a priority; it never reads or changes real tickets.

## API contract

| Method and route | Meaning |
|---|---|
| GET `/health` | The API process is running. |
| GET `/ready` | The model is loaded; otherwise returns 503. |
| POST `/v1/predict` | Validate and score a ticket. Invalid input returns 422. |

The request schema is strict: extra fields are rejected, and types are never converted silently. For example, `"followups": "0"` and `"followups": 0.5` both return 422, because a follow-up is a whole event.

**Example request:**

```json
{
  "hours_open": 2,
  "followups": 0,
  "service_interrupted": false
}
```

**Observed result in the Day 1 notebook test run (commit 171fccc):**

- 8 passed
- 200: `{"priority": "normal", "score": 0.004084, "model_version": "synthetic-lr-v1"}`
- 422: Invalid followups
- 503: Model unavailable

The 422 result verifies invalid follow-up input. The 503 result verifies that the service reports when the model is unavailable.

## Status

- [x] Day 1: Model API with validation and tests
- [ ] Day 2: Container and Compose verification
- [ ] Day 3: Pull request review and release

## Architecture and evidence

- Repository: [Your GitHub repository URL]
- Notebook: `notebooks/Awlawiya.ipynb`
- Day 1 Actions: [Your successful GitHub Actions URL]
- Commit: `171fccc`
