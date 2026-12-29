# AI Infrastructure Lab: Self-Hosted Model Serving

**Status: Lab Project**

## Overview

This lab investigates the infrastructure considerations involved in hosting an open-source model behind a controlled API. It approaches model serving from a Linux and systems-engineering perspective: runtime dependencies, resource constraints, network exposure, security, observability and troubleshooting.

## Lab objectives

- Inspect host resources and document model/runtime requirements.
- Deploy a model-serving runtime on Linux using containers where suitable.
- Understand CPU, memory, storage and optional GPU requirements.
- Restrict API access and handle credentials securely.
- Explore TLS termination and reverse-proxy patterns.
- Collect logs and metrics and define health checks.
- Run controlled requests and record resource and latency observations.

## Technical areas

Linux, Python, Docker or Podman, an open-source model-serving runtime, reverse proxying, and Prometheus/Grafana where practical.

## Reference workflow

1. Select an open model appropriate for the available hardware and license requirements.
2. Record host specifications and runtime dependencies.
3. Deploy the inference runtime and model.
4. Restrict network access and protect credentials.
5. Add health checks and operational visibility.
6. Run controlled inference tests and observe resource usage.
7. Document failure modes, security considerations and cleanup.

## Validation checklist

- [ ] Record hardware, model and runtime versions.
- [ ] Document deployment architecture and configuration.
- [ ] Verify API availability and access restrictions.
- [ ] Test health checks and inspect logs.
- [ ] Record resource use and representative latency.
- [ ] Document troubleshooting and security considerations.

## Notes

This is an experimental infrastructure lab. Model-specific deployment instructions, measured resource use and performance results will be added after validation. Do not publish secrets, private addresses or sensitive infrastructure details.
