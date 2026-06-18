# System Overview Spec

**Status:** Draft for review
**Last updated:** 2026-06-18
**Decision records:** [ADR-0001 FileSets](./adr/ADR-0001-file-sets-vs-zip.md) · [ADR-0002 Frontend](./adr/ADR-0002-frontend-stack.md) · [ADR-0003 Storage](./adr/ADR-0003-storage-backend.md) · [ADR-0004 Execution](./adr/ADR-0004-execution-backend.md)

## Purpose

This system manages **files** and runs **long-running engineering analysis jobs** against them. Users upload input files and submit analysis jobs through a web application; jobs execute as long-running scripts on a **pluggable execution backend** (OpenShift Kubernetes Jobs or an HPC/SLURM cluster, selected per analysis type — see ADR-0004); results are stored and returned to the user. Failed jobs are retried automatically.

The system is composed of three primary components:

1. **Frontend** — web UI for managing files, submitting jobs, and monitoring/retrieving results. *(Server-rendered HTMX + Pico.css behind the auth gateway; see `01-frontend.md` / ADR-0002.)*
2. **API (FastAPI)** — the control plane. Owns auth, file metadata, the job queue, and all client-facing endpoints. *(See `02-api.md`.)*
3. **Runner** — the execution plane. Leases queued jobs, stages input files to compute, submits/monitors the analysis scripts on the pluggable execution backend (Kubernetes Jobs or HPC/SLURM), collects outputs, and reports status. *(See `03-runner.md` / ADR-0004.)*

Deployment topology and trade-offs are covered separately in `04-deployment.md`.

## Architecture at a glance

```
                 ┌─────────────┐
                 │  Frontend   │  (HTMX, server-rendered)
                 └──────┬──────┘
                        │ HTTPS / JSON + presigned URLs (via auth gateway)
                        ▼
                 ┌─────────────┐         ┌──────────────────┐
                 │   FastAPI   │◄───────►│  Postgres        │  job state = source of truth
                 │  (control)  │         │  + metadata      │
                 └──────┬──────┘         └──────────────────┘
                        │  ▲
        presigned       │  │ status updates (DB / callback)
        up/download     ▼  │
                 ┌─────────────┐         ┌──────────────────┐
                 │ Object store│◄───────►│     Runner       │
                 │ (S3/MinIO/  │  stage  │  (orchestrator)  │
                 │   ODF RGW)  │  in/out └────────┬─────────┘
                 └─────────────┘            submit │ poll  (Scheduler protocol)
                                                   ▼
                                  ┌────────────────────────────────┐
                                  │   Pluggable execution backend  │
                                  │  OpenShift K8s Jobs  ─or─  HPC │
                                  │  (routed per analysis_type)    │  (SLURM)
                                  └────────────────────────────────┘
```

Two backends (API and Runner) communicate through **shared state in Postgres** rather than calling each other directly. This keeps them decoupled: the API never blocks on compute, and the Runner can be restarted or scaled independently. Large file bytes never flow through the API — clients and the Runner exchange them with the object store directly via presigned URLs.

## Why this shape

- **Files are large and jobs are slow.** Decoupling submission (fast, synchronous) from execution (slow, async) is the central design constraint. The API must return immediately after accepting a job.
- **Postgres as the single source of truth for job state.** A job is a database row with a status field. This gives durability, transactional retries, auditability, and a trivial way for both backends to agree on state — without requiring a message broker on day one. A broker (Redis/SQS) can be added later purely as a wake-up signal; correctness never depends on it.
- **The Runner is an orchestrator, not the compute.** The actual analysis runs on the execution backend (Kubernetes Jobs or HPC/SLURM). The Runner bridges the web world (object store, Postgres) and the batch world (the scheduler + scratch), and owns retry logic. The backend sits behind a `Scheduler` protocol so it can be swapped or routed per analysis type (ADR-0004).
- **Storage is Postgres + S3.** Durable state and the job queue live in Postgres; file bytes live in an S3-compatible object store (likely OpenShift Data Foundation / Ceph RGW or MinIO), accessed via presigned URLs. Both sit behind swappable backends (ADR-0003). Since HPC and OpenShift share no filesystem, compute always stages files in/out from S3.

## Core domain model

| Entity | Description | Owner |
|---|---|---|
| `User` | Authenticated principal; owns files and jobs. | API |
| `File` | Metadata for an uploaded artifact (name, size, checksum, storage key, content type). Bytes live in object store. | API |
| `FileSet` | Named, mutable, copyable collection of `(role, file_id)` entries — the unit a job is submitted from. | API |
| `Job` | A request to run an analysis. References a FileSet (snapshotted at submit), holds parameters, status, attempt count, timestamps, and a pointer to output files. | API (created) / Runner (advanced) |
| `JobAttempt` | One execution try of a job. Records the backend job id (K8s Job / SLURM), exit status, logs pointer, timing. Enables retry history and debugging. | Runner |
| `Artifact` / output `File` | Files produced by a job, registered back into the file store. | Runner |

### Job lifecycle (status machine)

```
QUEUED ──lease──► CLAIMED ──stage+submit──► RUNNING ──┬─► SUCCEEDED
   ▲                                                  │
   │                                                  ├─► FAILED (transient) ──retry?──► QUEUED
   └──────────────────── retry (backoff) ─────────────┘
                                                       └─► FAILED (permanent) ──► DEAD
   CANCELED  ◄── user/admin cancel from any pre-terminal state
```

- **Transient failures** (node died, scheduler timeout, staging I/O error, preemption) → eligible for automatic retry with backoff, up to `max_attempts`.
- **Permanent failures** (script exited non-zero due to bad input, validation error) → go to `DEAD` without retry; surfaced to the user with logs.
- Distinguishing the two is a Runner responsibility (see `03-runner.md`).

## Interaction contracts

The contracts between components are the most important thing to get right early, because they let the three pieces be built in parallel.

**Frontend ↔ API** — REST/JSON over HTTPS through the internal **auth gateway**, which injects a short-lived bearer token the API validates (see ADR-0002). The frontend never talks to the object store or the runner directly except via **presigned URLs** the API hands it for upload/download. Status is observed by HTMX polling `GET /jobs/{id}` (or an optional SSE stream, see API spec).

**API ↔ Runner** — no synchronous RPC in the baseline design. The API writes a `Job` row (`QUEUED`); the Runner leases it with a transactional `SELECT ... FOR UPDATE SKIP LOCKED` (or equivalent) and writes status back. This is the seam to scrutinize during review — an optional message queue or webhook callback can be layered on for lower latency without changing the contract.

**Runner ↔ Object store (S3)** — the Runner reads input files and writes output files using the same storage keys recorded in Postgres, via presigned URLs or direct SDK credentials.

**Runner ↔ execution backend** — via the `Scheduler` protocol (ADR-0004): for Kubernetes, create/watch `Job` objects; for HPC, `sbatch` + `sacct`/`squeue` polling or `slurmrestd`. Input/output staged from S3 to per-job scratch in both cases. Covered in the runner spec.

## Cross-cutting concerns

- **Auth & identity:** the API runs behind an internal gateway that injects a short-lived bearer token; the API validates it. The Runner uses a service identity, not user tokens (ADR-0002).
- **Idempotency:** job submission accepts an idempotency key so retried HTTP requests don't double-submit. Job leasing is idempotent via DB locks.
- **Observability:** structured logs from all three; the `JobAttempt` table is the audit trail; per-job logs stored as artifacts in the object store. Metrics: queue depth, job latency, retry rate, failure-by-class.
- **Security:** presigned URLs are short-lived and scoped per-object; the Runner's backend (HPC/K8s) and storage credentials are held only by the Runner, never the frontend.
- **Data retention:** define TTLs for inputs, outputs, and logs (open question — see below).

## Open decisions to resolve

1. **Execution-backend default** — Kubernetes Jobs vs. HPC/SLURM per analysis type; resolved by the ADR-0004 assessment (compute requirements + OpenShift offerings).
2. **Dispatch latency** — is DB polling (seconds of latency) acceptable, or do we add a broker/notify for near-instant pickup?
3. **Gateway header + token TTL** — exact injected header name and lifetime (drives frontend polling cadence; see ADR-0002).
4. **Multi-tenancy scope** — single org/team, or many isolated tenants? Affects authz model and storage partitioning.
5. **Retention/quotas** — how long files and results live; per-user storage limits.

> Settled: inputs as FileSets (ADR-0001), frontend HTMX (ADR-0002), Postgres + S3 storage (ADR-0003), pluggable execution backend (ADR-0004).
