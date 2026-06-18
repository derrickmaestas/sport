# Specs

Design specs for the file-storage + engineering-analysis job system. Drafts for brainstorming — open decisions are listed at the bottom of each doc.

| Doc | Covers |
|---|---|
| [00-system-overview.md](./00-system-overview.md) | Architecture, component interaction, domain model, job lifecycle, contracts |
| [01-frontend.md](./01-frontend.md) | Web UI: stack options, views, UX, API integration |
| [02-api.md](./02-api.md) | FastAPI control plane: endpoints, data model, file handshake, job submission |
| [03-runner.md](./03-runner.md) | Orchestrator: job leasing, execution backend, retries, staging |
| [04-deployment.md](./04-deployment.md) | Topology options, backend placement, trade-offs, CI/CD |

## Decision records (ADRs)

| ADR | Decision | Status |
|---|---|---|
| [ADR-0001](./adr/ADR-0001-file-sets-vs-zip.md) | Model job inputs as first-class **FileSets** instead of uploaded zips | Proposed |
| [ADR-0002](./adr/ADR-0002-frontend-stack.md) | Frontend stack: **HTMX + Pico.css** (Alpine.js if needed); SPA later | Proposed |
| [ADR-0003](./adr/ADR-0003-storage-backend.md) | Storage: **Postgres + S3** behind a pluggable storage protocol | Proposed |
| [ADR-0004](./adr/ADR-0004-execution-backend.md) | Execution: **pluggable Scheduler** (K8s Jobs vs SLURM); default deferred | Proposed |

## Decisions settled so far

- **Inputs** are first-class FileSets (copyable/editable, role-tagged); jobs snapshot the set at submit. *(ADR-0001)*
- **Frontend** is server-rendered HTMX + Pico.css behind the auth gateway; SPA reserved for later. *(ADR-0002)*
- **Storage** is Postgres (state + job queue) + S3 (blobs, presigned URLs), kept behind a swappable protocol. *(ADR-0003)*
- **Execution backend** is pluggable and routed per `analysis_type`; OpenShift Jobs vs HPC/SLURM chosen via the ADR-0004 assessment. *(ADR-0004)*

## Decisions still open

1. Execution-backend default — run the ADR-0004 checklists (compute requirements + OpenShift offerings), then set routing.
2. Dispatch latency — DB-polling baseline vs. adding a Redis/NOTIFY wake-up.
3. Gateway header name + token TTL (drives frontend polling cadence).
4. Multi-tenancy scope and data retention/quotas.
