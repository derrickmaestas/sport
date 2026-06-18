# ADR-0003: Storage backend — Postgres for state, S3 for blobs, behind a pluggable storage protocol

**Status:** Proposed
**Date:** 2026-06-18
**Deciders:** Backend/API owners, platform/OpenShift owners
**Related:** [00-system-overview.md](../00-system-overview.md), [04-deployment.md](../04-deployment.md), [ADR-0001 — FileSets vs. zip](./ADR-0001-file-sets-vs-zip.md)

## Context

The prototype stores files on an **OpenShift PVC (filesystem)** and keeps job/zip metadata in **SQLite**. The system is moving to a split API + Runner architecture with horizontal scaling, a job queue that requires concurrent leasing, and (per ADR-0001) immutable, content-addressed files grouped into FileSets.

Two facts settle the storage question:

- **HPC and OpenShift do not share a filesystem.** The one strong advantage of a PVC for blobs — zero-copy staging to compute — does not apply. Inputs will be copied to the execution environment regardless of backend.
- **The prototype already abstracts storage behind a protocol/interface**, so swapping the blob backend is a low-cost change.

## Decision

- **Metadata & coordination → Postgres.** All durable state (users, files, file_sets, jobs, job_inputs, job_attempts, job_outputs) lives in Postgres, which also serves as the job queue via row-level locking.
- **Blobs → S3-compatible object store.** Input and output file bytes live in object storage, accessed by clients and the Runner via presigned URLs. On OpenShift this is most likely satisfied by existing OpenShift Data Foundation (Ceph RGW) or a MinIO deployment.
- **Keep the storage protocol.** Retain the prototype's `StorageBackend` abstraction with at least `PVCBackend` and `S3Backend` implementations. Default to S3; PVC remains available for local/dev or a future shared-FS scenario.

Large blobs are **never** stored in the database (no `bytea`/BLOB for engineering files).

## Options Considered

### Option A: SQLite + PVC (status quo)
| Dimension | Assessment |
|-----------|------------|
| Complexity | Low (single pod) |
| Concurrency | **Fails** with multi-pod API/Runner; SQLite locking is unreliable over networked FS |
| Scalability | Poor — bytes flow through the pod; PVC capacity is fixed |
| Ops | Manual backups |

**Pros:** simplest possible; already built; fine for a one-pod prototype.
**Cons:** SQLite can't be the coordination point for a split, scaled system; PVC blobs mean no presigned URLs and app-mediated transfers; manual backup/lifecycle.

### Option B: Postgres + PVC
| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium |
| Concurrency | Good (Postgres) |
| Scalability | Limited — RWX sharing caveats; bytes through the app; fixed capacity |
| Ops | Manual blob backup/lifecycle |

**Pros:** real concurrency; would enable zero-copy staging **if** HPC shared the FS.
**Cons:** HPC does **not** share the FS, so the only compelling reason for PVC blobs is gone; left with app-mediated transfers and capacity management.

### Option C: Postgres + S3 (recommended)
| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium |
| Concurrency | Good (Postgres) |
| Scalability | Strong — presigned URLs keep bytes off the app; elastic capacity; dedup-friendly |
| Ops | Built-in versioning/lifecycle/replication; likely already available via ODF/MinIO |

**Pros:** matches the FileSet/presigned-URL design; independent scaling; clean stage-in/out the Runner already performs; probably no new infra on OpenShift.
**Cons:** object store is not POSIX — compute must stage in/out (already part of the design); one more service to operate if not already present.

### Option D: Postgres only (blobs as `bytea`)
Rejected. Storing large engineering files in the database bloats backups and WAL and degrades performance. Postgres is for metadata, not big blobs.

## Trade-off Analysis

With no shared filesystem, PVC's distinguishing benefit disappears and S3's advantages dominate: presigned URLs remove large bytes from the API path, capacity is elastic, and content-addressed dedup fits the immutable File model. Postgres is required independently of the blob choice because the split, scaled architecture needs concurrent writers and `SELECT … FOR UPDATE SKIP LOCKED` for job leasing — neither of which SQLite provides safely over networked storage. Keeping the storage protocol means this is a reversible, low-risk decision: if a shared-FS or local-dev scenario arises, the PVC backend is still there.

## Consequences

Easier: horizontal scaling of API and Runner; large uploads/downloads bypass the app; backups, lifecycle, and dedup handled by the platform.
Harder / accepted: compute must stage files in/out from S3 (already designed into the Runner); one object-store dependency to operate (likely already present via ODF/MinIO).
Revisit: only if a future execution backend shares a filesystem with OpenShift, which would re-open the PVC zero-copy case.

## Action Items

1. [ ] Confirm an S3-compatible endpoint on OpenShift (ODF/Ceph RGW or MinIO) and provision a bucket per environment.
2. [ ] Stand up Postgres (operator or managed) and migrate metadata off SQLite (Alembic baseline).
3. [ ] Keep/define the `StorageBackend` protocol; ensure `S3Backend` (default) and `PVCBackend` both satisfy it.
4. [ ] Move job-zip/blob storage out of SQLite; register files as immutable content-addressed objects (ADR-0001).
5. [ ] Update `00-system-overview.md` and `04-deployment.md` to name Postgres + S3 as the baseline.
