# Awlawiya | Ticket Priority Prediction API

**Awlawiya AI Software Engineering Workshop – SDAIA Academy**

A FastAPI-based Machine Learning service that predicts support ticket priority as either `normal` or `high`, using ticket information such as hours open, follow-ups, and service interruption status.

This project demonstrates the development and delivery of an AI-powered API through software engineering practices, including input validation, automated testing, containerization, continuous integration, and peer review.

---

## Project Overview

The service receives support ticket information and returns a predicted priority with an associated score.

### Key Capabilities

- Machine Learning-based ticket priority prediction.
- REST API development using FastAPI.
- Input validation and structured error handling.
- Automated testing using Pytest.
- Docker containerization.
- Docker Compose service orchestration.
- Automated CI workflows using GitHub Actions.
- Code quality and static analysis using Ruff and Mypy.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | API health check |
| GET | `/ready` | Model readiness check |
| POST | `/v1/predict` | Predict support ticket priority |

### Example Request

```json
{
  "hours_open": 2,
  "followups": 0,
  "service_interrupted": false
}
```

### Prediction Output

The service returns:
- Predicted priority: `normal` or `high`.
- Prediction score between 0 and 1.
- Model version.

### Input Validation and Error Handling

- Invalid requests return HTTP `422`.
- Unavailable models return HTTP `503`.
- Input validation ensures requests follow the expected API contract.

---

## Technology Stack

| Area | Technology |
|---|---|
| Programming Language | Python |
| API Framework | FastAPI |
| Testing | Pytest |
| Code Quality | Ruff |
| Static Type Checking | Mypy |
| Containerization | Docker |
| Orchestration | Docker Compose |
| CI/CD | GitHub Actions |
| Version Control | Git and GitHub |

---

## Project Development

### Day 1 – Model API

- Developed the FastAPI service and integrated the prediction model.
- Implemented input validation and API testing.
- Added an invalid-input test.

**Verification Results:**
- 8 tests passed.
- GitHub Actions workflow successful.

### Day 2 – Docker Compose

- Packaged the API into a Docker image.
- Configured Docker Compose and model readiness checks.
- Added a non-root user.
- Added OCI image metadata.

**Verification Results:**

```text
PASS host address=127.0.0.1:8081
PASS OCI title=Awlawiya Ticket Priority Service
```

- 13 tests passed.
- Docker Compose acceptance passed.
- GitHub Actions workflow successful.

[View Day 2 Workflow](https://github.com/reham977/https-github.com-reham977-awlawiya-reham-sdaia/actions/runs/49244634097)

### Day 3 – Review and Quality Gates

- Added Python source compilation to the GitHub Actions workflow.
- Performed regression testing by modifying and restoring the priority threshold.
- Verified code quality using Ruff.
- Verified formatting using Ruff.
- Performed static type checking using Mypy.
- Completed automated testing with Pytest.
- Opened a Pull Request and completed peer review.
- Documented reviewer feedback, responses, and testing evidence.

**Verification Results:**
- 13 tests passed.
- Review quality gates passed.
- GitHub Actions verification successful.
- Pull Request #1 approved by a peer reviewer.

---

## Architecture

The project architecture and technical implementation are documented in a separate file.

See [ARCHITECTURE.md](ARCHITECTURE.md) for:

- Runtime request flow between the client, API, and prediction model.
- Docker Compose services and port mapping.
- Build and verification workflow through GitHub Actions.

---

## Continuous Integration

GitHub Actions automates the project's verification process.

The workflow includes:

1. Project materialization.
2. Python source compilation.
3. Dependency installation and automated testing.
4. Ruff linting and formatting checks.
5. Mypy static type checking.
6. Review quality gates.
7. Docker Compose acceptance and verification.

[View GitHub Actions](../../actions)

---

## Code Review and Testing Evidence

The project includes a documented peer review and regression testing process.

- [Pull Request #1 – Day 3 Review and Release](../../pull/1)
- [Review Documentation – REVIEW.md](REVIEW.md)
- Regression and repaired workflow run links are documented in `REVIEW.md`.

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
├── notebooks/
├── sync/
├── tools/
├── .gitignore
├── ARCHITECTURE.md
└── README.md
```

The project notebook is maintained as the primary source of the workshop implementation.

---

## Project Status

| Stage | Description | Status |
|---|---|---|
| Day 1 | Model API and automated testing | Completed |
| Day 2 | Docker and Compose verification | Completed |
| Day 3 | Regression testing, quality gates, and peer review | Completed |
| Release | Image publishing and staging verification | Pending |

Release and staging evidence will be added after the release workflow is executed successfully.

---

## Acknowledgment

Developed as part of the **Awlawiya AI Software Engineering Workshop**, organized by **SDAIA Academy**.

[Visit SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)
