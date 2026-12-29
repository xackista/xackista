# MLOps: Model Packaging, API Serving and Monitoring

**Status:** Planned learning project

## Objective
Take a trained scikit-learn model and package it as a versioned inference service with repeatable deployment and basic operational monitoring.

## What this project will demonstrate
- Reproducible training and model versioning
- Model serialization and loading
- REST inference API
- Input validation and automated tests
- Container image build and deployment
- Health checks, structured logs and latency monitoring
- A simple CI workflow

## Proposed stack
Python, scikit-learn, FastAPI, Docker or Podman, pytest and GitHub Actions.

## Suggested workflow
1. Train and save a baseline model.
2. Build a FastAPI endpoint for validated predictions.
3. Add unit and API tests.
4. Containerize the service.
5. Add readiness and liveness endpoints.
6. Record request counts, errors and response latency.
7. Document versioning, rollback and model-refresh considerations.

## Completion criteria
Provide reproducible commands, API examples, test output, container build instructions and a discussion of model drift and monitoring limitations.

**Note:** This is a project blueprint. Deployment and performance claims will be added only after validation.
