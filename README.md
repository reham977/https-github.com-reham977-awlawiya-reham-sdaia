# Awlawiya | Ticket Priority Prediction API

A FastAPI service that predicts support ticket priority (`normal` or `high`) using ticket information such as hours open, follow-ups, and service interruption status.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/ready` | Model readiness |
| POST | `/v1/predict` | Predict ticket priority |

Invalid requests return `422`, while unavailable models return `503`.

## Day 1 – Model API

- Developed the FastAPI service and integrated the prediction model.
- Implemented input validation and API testing.
- Added an invalid-input test.

**Results:** 8 tests passed  
**GitHub Actions:** Successful

## Day 2 – Docker Compose

- Packaged the API into a Docker image.
- Configured Docker Compose and model readiness checks.
- Added a non-root user and OCI image title.

**Verification Results:**

```text
PASS host address=127.0.0.1:8081
PASS OCI title=Awlawiya Ticket Priority Service
```

**Results:** 13 tests passed  
**Docker Compose Acceptance:** Passed  
**GitHub Actions:** Successful

[View Day 2 Workflow](https://github.com/reham977/https-github.com-reham977-awlawiya-reham-sdaia/actions/runs/49244634097)

## Architecture

The architecture documentation includes:
- Runtime request flow between the client, API, and model.
- Docker Compose services and port mapping.
- Build and verification flow through GitHub Actions.

See [ARCHITECTURE.md](ARCHITECTURE.md) for details.
