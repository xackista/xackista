# MLOps: Model Packaging, API Serving and Monitoring

**Status: Lab Project**

## Overview

This lab explores the engineering steps between training a machine-learning model and operating it as a service. It focuses on packaging, API design, testing, containerization and the operational signals needed to understand an inference service.

## Lab objectives

- Serialize and load a trained model with a traceable version.
- Expose inference through a REST API.
- Validate request data and handle invalid input safely.
- Add automated unit and API tests.
- Build and run a container image.
- Explore health endpoints, structured logging and inference metrics.
- Consider model refresh, rollback and drift monitoring.

## Technical stack

Python, scikit-learn, FastAPI, Docker or Podman, pytest and GitHub Actions.

## Reference workflow

1. Train a small baseline model and define its input schema.
2. Package preprocessing and prediction consistently.
3. Implement an inference endpoint and input validation.
4. Add unit tests and API-level tests.
5. Containerize the service and document its runtime configuration.
6. Add health checks and operational metrics.
7. Review versioning, rollback and model-update considerations.

## Validation checklist

- [ ] Reproducible model training and serialization.
- [ ] Documented API schema and example requests.
- [ ] Tests for valid and invalid inputs.
- [ ] Repeatable container build and run instructions.
- [ ] Health checks and useful application logs.
- [ ] Basic latency and error monitoring.
- [ ] Notes on model lifecycle and monitoring limitations.

## Notes

This is an engineering lab for exploring MLOps practices. Deployment behavior, test results and performance measurements should be documented only after they have been run and verified.
