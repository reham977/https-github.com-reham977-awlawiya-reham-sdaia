# Architecture – Awlawiya Ticket Priority API

## 1. Runtime Request Flow

The client sends a prediction request to the FastAPI service.

1. `main.py` validates the incoming request.
2. Invalid input returns HTTP `422`.
3. If the model is unavailable, the API returns HTTP `503`.
4. For valid requests, `domain.py` applies the prediction logic.
5. `model_adapter.py` generates the model score.
6. The API returns the priority, score, and model version with HTTP `200`.

![Runtime Request Flow](notebooks/runtime-flow.png)

## 2. Docker Compose Architecture

The application runs through two Compose services:

- **API:** Runs the FastAPI application on container port `8000`.
- **Smoke:** Sends HTTP requests to verify readiness and prediction behavior.

### Port Mapping

| Connection | Port |
|---|---|
| Host | `127.0.0.1:8081` |
| API container | `8000` |
| Smoke to API | `api:8000` |

## 3. Build & Verification Flow

1. GitHub Actions materializes the project files.
2. Dependencies are installed and tests are executed.
3. Docker Compose builds and starts the API image.
4. The API health check verifies model readiness.
5. The Smoke service tests the running API.
6. GitHub Actions verifies the port mapping and OCI image title.

## 4. Design Considerations

- API validation is separated from prediction logic.
- Model loading is handled independently.
- The application can be running while the model is unavailable; readiness and prediction return HTTP `503`.
- Docker Compose ensures smoke tests run only after the API is healthy.
