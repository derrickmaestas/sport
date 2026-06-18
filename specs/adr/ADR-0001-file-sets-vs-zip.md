# ADR-0001: Model job inputs as first-class FileSets instead of uploaded zip files

**Status:** Proposed
**Date:** 2026-06-18
**Deciders:** Backend team, API owners, Runner owners

## Context

Every analysis job takes a set of input files, where each file plays a specific **role** (e.g. mesh, material, boundary conditions), and the required roles vary by job type. The files for a job are always submitted together as one logical unit.

The current prototype handles this by having the client upload files that the API bundles into a **zip**, stored via a `zips/` endpoint and passed to the Runner alongside a `jobs/` record. This has worked well enough to prove the concept, and the team is comfortable with it: it's simple, it's one artifact, and "one zip per job" is an easy mental model.

A new product requirement has surfaced that stresses this design: **users want to copy an existing set of inputs to create a new one, and edit a set** (swap a file, add one, change a role) without re-uploading everything. We also expect inputs to grow large (engineering datasets), some to be reused across many jobs, and we need per-file validation and an audit trail of exactly what ran.

The forces at play:

- **Simplicity / familiarity** — the zip approach is already built and understood.
- **Copy & edit** — the new requirement needs files to be individually addressable.
- **Reuse & size** — large files reused across jobs shouldn't be re-uploaded or re-bundled repeatedly.
- **Validation** — we want to catch a missing or wrong-role file *before* a multi-hour HPC job runs.
- **Reproducibility** — a job's record must reflect exactly what ran, even if inputs are later edited.
- **Keeping bytes off the API** — large uploads should go straight to object storage, not be buffered and repackaged server-side.

## Decision

Replace the public `zips/` concept with two first-class entities:

- **File** — an immutable, content-addressed artifact (identity = checksum), uploaded once directly to object storage.
- **FileSet** — a named, owned, mutable collection of `(role, file_id)` entries. This is the unit users copy and edit, and the thing a job consumes.

A **Job** references a FileSet but **snapshots** its entries at submission time into immutable `job_inputs`, so later edits to the set never change what a past job ran.

Zipping does not go away — it moves. If an analysis script wants a zip or a particular directory layout on HPC scratch, the **Runner** assembles it at stage-in. Packaging becomes an internal Runner detail dictated by the script, not an API-facing concept.

## Options Considered

### Option A: Keep zip files (`zips/` endpoint) — status quo

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low (already built) |
| Cost | Low up front; rework cost later |
| Scalability | Poor — server-side repackaging of large files; re-upload on reuse |
| Team familiarity | High |

**Pros:**
- Already implemented and understood; zero migration cost today.
- One opaque artifact is trivial to hand to the Runner and stage to HPC.
- Atomic by construction — a job's inputs can't be partially present.

**Cons:**
- **Copy/edit is painful** — satisfying the new requirement means unzip → mutate → re-zip on every change; no per-file addressing.
- **Opaque to the API/DB** — no per-file checksum, size, content-type, or role; role must be smuggled in via filename conventions or an in-zip manifest.
- **No reuse/dedup** — the same 4 GB mesh is re-uploaded and re-bundled for every job that uses it.
- **Bytes flow through the API** — building the zip means buffering large files server-side, contradicting the presigned-upload model and pressuring API memory/disk.
- **Weak validation** — can't tell a user "your boundary-conditions file is missing" until the job is already running.
- **Weaker audit** — harder to record precisely which file (by checksum) filled which role.

### Option B: First-class Files + FileSets, job snapshots the set (proposed)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium (new entities + migration) |
| Cost | Higher up front; lower ongoing |
| Scalability | Strong — content-addressed dedup, direct-to-store uploads, reference-only copies |
| Team familiarity | Medium (standard pattern, but new to this codebase) |

**Pros:**
- **Copy = clone references** (`POST /file-sets/{id}/copy`) and **edit = mutate entries** (`PATCH /file-sets/{id}`) — exactly the requested workflow, and cheap because bytes are never moved.
- **Per-file metadata** (checksum, size, role) enables early validation against a per-`analysis_type` manifest of required roles and cardinality.
- **Reuse/dedup for free** — immutable content-addressed files are uploaded once and shared across sets and jobs.
- **Bytes bypass the API** via presigned uploads/downloads; the API only handles metadata.
- **Reproducible runs** — the job snapshots set contents at submit, so editing a set later doesn't rewrite history.
- The user-facing "one bundle per job" mental model is preserved — a FileSet *is* that bundle, just transparent.

**Cons:**
- More schema and endpoints than a single `zips/` route; a migration is required.
- Atomicity is now enforced by validation (manifest check at submit) rather than by the zip being a single object.
- Slightly more concepts for clients to learn (File vs. FileSet vs. Job snapshot).

### Option C: Hybrid — keep zip as the storage format, add a manifest

Store the zip as today, but require an internal `manifest.json` declaring roles, and read it server-side for validation.

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium |
| Cost | Medium |
| Scalability | Poor (still re-uploads/re-bundles; still opaque to copy/edit) |
| Team familiarity | High |

**Pros:** smaller change from today; gives role validation without a full data-model shift.
**Cons:** still no cheap copy/edit, no dedup, and bytes still flow through the API to build/read the zip. Solves validation but not the requirement that actually triggered this ADR.

## Trade-off Analysis

The decisive force is the **new copy-and-edit requirement**, which the zip model fundamentally fights: a zip is an opaque blob, and "copy then tweak one file" requires unpacking and repacking it every time. Options A and C both leave us re-uploading and re-bundling large files and keep inputs invisible to the API, which also blocks early validation of expensive HPC jobs.

Option B costs more now — new entities, endpoints, and a migration — but it directly delivers the requested workflow, and it aligns with decisions already in the broader system design (immutable content-addressed files, presigned uploads that keep large bytes off the API, Postgres as the source of truth with `job_inputs` capturing what ran). The "single bundle" ergonomics the team values are preserved: a FileSet is that bundle, and the Runner still produces a real zip for the script if needed.

In short: the zip is doing two jobs — transporting bytes *and* encoding roles. Option B keeps the transport (now Runner-side, only when the script needs it) and promotes roles to explicit, validated, copyable metadata.

## Consequences

What becomes easier:
- Copying and editing input sets becomes a cheap, first-class operation.
- Validating a job's inputs before it consumes hours of HPC time.
- Reusing large files across jobs without re-upload; automatic dedup.
- Auditing exactly which file (by checksum) filled which role in any past run.

What becomes harder / what we take on:
- A schema migration and new endpoints (`/files`, `/file-sets`, `/file-sets/{id}/copy`); retire `/zips`.
- Clients learn File vs. FileSet vs. Job; the frontend renders role-based forms from the manifest.
- The Runner gains a stage-in step that assembles the script's expected layout (incl. building a zip when required).

What we'll need to revisit:
- The per-`analysis_type` role manifest format and where it lives (recommend DB-managed catalog).
- Retention/GC for orphaned files and superseded sets.
- Whether a backward-compatible `zips/` shim is worth keeping during migration.

## Action Items

1. [ ] Agree on the File / FileSet / Job-snapshot model and the `(role, file_id)` entry shape.
2. [ ] Define the per-`analysis_type` role manifest (required roles + cardinality) and where it's stored.
3. [ ] Schema migration: `files`, `file_sets`, `file_set_entries`, snapshot into `job_inputs`.
4. [ ] Implement endpoints: create/view/edit/copy FileSet; submit Job from a set; retire `zips/`.
5. [ ] Move zip/directory assembly into the Runner's stage-in step.
6. [ ] Decide on a migration path for existing zip-based prototype data (and any temporary shim).
7. [ ] Update `02-api.md` to reflect the FileSet model.
