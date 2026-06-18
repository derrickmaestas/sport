# API Component Spec — FastAPI

**Status:** Draft for review
**Last updated:** 2026-06-18
**Related:** [ADR-0001 — FileSets vs. zip](./adr/ADR-0001-file-sets-vs-zip.md)

## Role

The API is the **control plane**. It is the only component the frontend talks to, and it is the system of record for users, files, and jobs. It is deliberately **thin and stateless at the request level** — it accepts work, writes durable state to Postgres, and returns immediately. It never executes analysis and never streams large file bytes through itself.

## Responsibilities

- Authenticate and authorize every request.
- Register file metadata and broker file upload/download via presigned URLs.
- Manage **FileSets** — named, copyable, editable collections of role-tagged files that serve as job inputs (see ADR-0001).
- Accept job submissions, validate them against the analysis-type role manifest, and enqueue them (write `QUEUED` rows).
- Expose job status, history, logs, and output files.
- Support cancel and manual retry.
- Enforce quotas, idempotency, and tenancy boundaries.

Explicitly **not** its responsibility: running jobs, talking to HPC, moving file bytes, or deciding retry timing (that's the Runner).

## Tech stack

- **FastAPI** + **Pydantic v2** for request/response models and validation.
- **Uvicorn/Gunicorn** workers behind the platform load balancer.
- **SQLAlchemy 2.0** (async) + **Alembic** for schema migrations.
- **Postgres** as the primary datastore.
- **boto3 / aioboto3** (or MinIO SDK) for presigned URL generation.
- **Authlib / python-jose** for OIDC/JWT validation.
- Optional: **Redis** for rate limiting and (later) a job-ready notification channel.

## API surface (v1)

All routes are versioned under `/api/v1`. JSON bodies, bearer auth, RFC-7807 problem+json errors.

### Files

```
POST   /files                 # create file record, returns presigned PUT URL
PUT    (presigned, to store)  # client uploads bytes directly to object store
POST   /files/{id}/complete   # confirm upload; API verifies size/checksum
GET    /files                 # list caller's files (paginated, filterable)
GET    /files/{id}            # metadata
GET    /files/{id}/download   # returns short-lived presigned GET URL
DELETE /files/{id}            # soft-delete; tombstone + async GC
```

Upload is a **three-step handshake**: reserve metadata → client uploads to store → confirm. This keeps large bytes off the API and lets the API verify the checksum before a file is usable as a job input.

Files are **immutable and content-addressed** — identity is the checksum, each distinct file is uploaded once, and identical content dedupes automatically. This is what makes copying a FileSet cheap (references, not bytes).

### FileSets

A FileSet is a named, owned, **mutable** collection of `(role, file_id)` entries. It is the unit users assemble, copy, and edit, and the thing a job consumes. It replaces the prototype's `zips/` concept (see ADR-0001).

```
POST   /file-sets                 # create a set (optionally with initial entries)
GET    /file-sets                 # list caller's sets
GET    /file-sets/{id}            # entries (role + file), validation status
PATCH  /file-sets/{id}            # edit: add / remove / swap entries, rename
POST   /file-sets/{id}/copy       # clone entries into a new editable set
DELETE /file-sets/{id}            # soft-delete
```

- **Copy** clones the `(role, file_id)` entries only — no bytes move, because files are immutable/content-addressed.
- **Edit** mutates entries on the working set; it does **not** affect any job already submitted from it (jobs snapshot — see below).
- `GET /file-sets/{id}` reports validation against the target analysis-type's role manifest (which roles are satisfied, which are missing or over-cardinality), so the frontend can guide the user before submit.

### Jobs

```
POST   /jobs                  # submit a job (idempotency-key header supported)
GET    /jobs                  # list caller's jobs (filter by status, time)
GET    /jobs/{id}             # full job detail + current status + attempts
GET    /jobs/{id}/logs        # presigned URL(s) to log artifacts
GET    /jobs/{id}/outputs     # list output files (presigned download)
POST   /jobs/{id}/cancel      # request cancellation
POST   /jobs/{id}/retry       # manual re-queue of a DEAD/FAILED job
GET    /jobs/{id}/events      # optional: SSE/websocket status stream
```

### Submission payload (sketch)

```jsonc
POST /api/v1/jobs
{
  "analysis_type": "stress_solve",      // selects which script/recipe runs
  "file_set_id": "fs_abc",              // the set of role-tagged inputs to run
  "parameters": { "iterations": 5000 },
  "resources": { "cpus": 64, "mem_gb": 256, "walltime_min": 720 },  // optional hints
  "max_attempts": 3
}
```

On submit the API validates the referenced FileSet against the analysis-type role manifest, then **snapshots** the set's `(role, file_id)` entries into immutable `job_inputs`. The set stays editable afterward; the job records exactly what ran. Response is `202 Accepted` with the created `Job` (`status: QUEUED`) and a `Location` header.

(Direct submission with an inline input list — bypassing a saved set — can be offered as a convenience: the API would create an ephemeral FileSet, or accept entries inline and snapshot them the same way. Default UX is "submit from a saved set.")

## Data model (API-owned tables)

- **users** — id, external OIDC subject, email, org/tenant, role.
- **files** — id, owner_id, name, storage_key, size_bytes, checksum, content_type, status (`RESERVED`/`READY`/`DELETED`), created_at. Immutable, content-addressed by checksum.
- **file_sets** — id, owner_id, name, analysis_type (optional target, for validation hints), created_at, updated_at. Mutable, editable, copyable.
- **file_set_entries** — file_set_id, file_id, role. The mutable `(role, file)` membership of a set.
- **jobs** — id, owner_id, analysis_type, source_file_set_id (provenance only), parameters (jsonb), resources (jsonb), status, attempt_count, max_attempts, idempotency_key, created_at, updated_at, leased_by, leased_at.
- **job_inputs** — job_id, file_id, role. **Snapshot** of the FileSet entries taken at submission; immutable, so editing the source set never alters past runs.
- **job_attempts** — id, job_id, attempt_no, scheduler_job_id, state, exit_code, failure_class, started_at, finished_at, logs_key. *(written by Runner, read by API)*
- **job_outputs** — job_id ↔ file_id, role (result/log/intermediate). *(written by Runner)*

`source_file_set_id` records which set a job came from (for "re-run from set" / provenance), but `job_inputs` is the authoritative record of what ran.

Indexes that matter: `jobs(status, created_at)` for the Runner's lease query, `jobs(owner_id, status)` for user listings, `file_set_entries(file_set_id)`, unique `(owner_id, idempotency_key)`.

## Key behaviors

**Idempotent submission.** Clients send an `Idempotency-Key`. A repeated key for the same user returns the original job instead of creating a duplicate — protects against retried HTTP calls and double-clicks.

**Enqueue, don't dispatch.** `POST /jobs` validates the FileSet (files exist, are `READY`, owned by caller) against the analysis-type role manifest, snapshots its entries into `job_inputs`, writes a `QUEUED` job row — all in one transaction — and returns. The API does not contact the Runner. If a low-latency notify channel exists (Redis pub/sub), the API publishes a lightweight "job ready" ping after commit — best-effort, never required for correctness.

**Snapshot at submit.** FileSets are mutable; jobs are not. Submission copies the set's `(role, file_id)` entries into immutable `job_inputs`, so a user can edit or delete the source set afterward without affecting any job already submitted. This is what preserves reproducibility and audit.

**Status is read from the DB.** `GET /jobs/{id}` reflects whatever the Runner last wrote. The optional `/events` stream is backed by Postgres `LISTEN/NOTIFY` or polling — a convenience, not a separate source of truth.

**Manual retry.** `POST /jobs/{id}/retry` is allowed on `FAILED`/`DEAD` jobs: it resets status to `QUEUED` and increments `max_attempts` if needed. Automatic retries are the Runner's domain; this endpoint is the human override.

**Authorization.** Every file/job access checks `owner_id == caller` (plus tenant scoping and admin override). The Runner authenticates with a separate service credential and is authorized to read any job and write status/outputs.

## Validation & limits

- Reject jobs whose FileSet references non-`READY` or non-owned files.
- Validate the FileSet against the analysis-type **role manifest**: every required role present, cardinality satisfied (e.g. exactly one `mesh`, one-or-more `boundary_conditions`), no unknown roles. Reject early with a clear, per-role error so users never burn HPC hours on an incomplete set.
- Enforce per-user concurrent-job and storage quotas at submission time.
- Validate `parameters`/`resources` against the per-`analysis_type` schema. The analysis-type registry holds both the parameter schema and the role manifest, served to the frontend: `GET /analysis-types` (and `GET /analysis-types/{type}` for the full manifest the FileSet editor renders against).

## Open questions

- **Analysis-type registry:** static config vs. DB-managed catalog (parameter schema + role manifest) the API serves to the frontend? (Recommend DB-managed for flexibility.)
- **Direct vs. saved-set submission:** support inline-input submission (ephemeral set) in addition to `file_set_id`, or require a saved set always?
- **Zip migration shim:** keep a temporary `zips/`-compatible endpoint during migration of prototype data? (See ADR-0001 action items.)
- **Streaming vs. polling for status:** ship polling first; add SSE only if UX needs it.
- **Webhook callback from Runner:** allow the Runner to `POST` status to the API instead of writing Postgres directly? Adds coupling but enables API-side validation. Default: Runner writes Postgres directly.
