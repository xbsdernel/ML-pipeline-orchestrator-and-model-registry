# ML Pipeline Orchestrator & Model Registry

A distributed machine learning pipeline orchestration platform built with Python and AWS. It enables ML engineers to define, execute, monitor, and reproduce ML workflows through DAG-based task execution, content-addressed caching, distributed workers, and centralized model versioning.

## Key Features

- **DAG-Based Workflows:** Define ML pipelines as typed Python tasks with dependency validation and cycle detection.
- **Intelligent Caching:** Reuse previously generated outputs using content-addressed cache keys based on task code, parameters, dependencies, and input artifacts.
- **Distributed Execution:** Schedule tasks across Dockerized workers using lease-based queues, heartbeats, automatic retries, and failure recovery.
- **Fault Tolerance:** Support at-least-once task delivery, idempotent commits, and fencing tokens to prevent stale workers from overwriting newer results.
- **Artifact Management:** Store and retrieve versioned artifacts using local storage or Amazon S3, with content-addressed storage and garbage collection.
- **Model Registry:** Track model versions, metrics, training lineage, and promotion stages with metric-based approval gates.
- **CLI & Python SDK:** Define pipelines, execute runs, inspect task status, explain cache misses, promote models, and roll back versions.

## Architecture

The platform consists of five main components:

1. **Pipeline API:** Defines typed tasks, inputs, outputs, parameters, and resource requirements.
2. **Scheduler:** Validates DAGs, determines execution order, manages task states, and schedules retries.
3. **Queue & Workers:** Distributes tasks through lease-based queues with heartbeat monitoring and recovery.
4. **Artifact Store:** Manages content-addressed outputs using local storage or Amazon S3.
5. **Model Registry:** Tracks model versions, experiment lineage, evaluation metrics, and deployment stages.

## Tech Stack

- **Python** — Core platform, pipeline API, SDK, and CLI.
- **SQLite / PostgreSQL** — Execution state and queue persistence.
- **AWS S3 & SQS** — Cloud artifact storage and distributed task queues.
- **Docker** — Isolated worker execution.
- **boto3** — AWS integration.
- **pytest & Hypothesis** — Unit, integration, and property-based testing.
- **Moto / LocalStack** — AWS service testing.
- **GitHub Actions** — Continuous integration.

## Reliability & Evaluation

The platform focuses on distributed systems correctness and operational reliability.

Key engineering concerns include:

- Task idempotency and at-least-once delivery.
- Lease expiration, heartbeats, and worker recovery.
- Fencing tokens and safe task commits.
- Deterministic caching and reproducible execution.
- Retry policies with exponential backoff and jitter.
- Atomic artifact publishing and safe garbage collection.
- Model promotion gates, rollback, and audit logging.

A fault-injection harness and deterministic simulator are used to test worker crashes, duplicate deliveries, expired leases, and failure recovery.

## Example Workloads

The orchestrator runs real machine learning workflows, including data preparation, model training, and evaluation pipelines. Existing ML projects can be integrated as pipeline tasks, allowing model versions to be promoted only when their evaluation metrics satisfy predefined thresholds.

## Project Goals

Build a reliable, reproducible ML infrastructure platform that demonstrates practical experience with distributed systems, workflow orchestration, cloud computing, fault tolerance, and machine learning infrastructure.
