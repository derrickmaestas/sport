# Runner Component Spec

**Status:** Draft for review
**Last updated:** 2026-06-18
**Related:** [ADR-0003 Storage](./adr/ADR-0003-storage-backend.md) · [ADR-0004 Execution backend](./adr/ADR-0004-execution-backend.md)

## Role

The Runner is the **execution plane**. It turns `QUEUED` job rows into actual computation and reports results back. The heavy work runs on a **pluggable execution backend** — OpenShift **Kubernetes Jobs** or an **HPC/SLURM** cluster, selected per `analysis_type` (ADR-0004) — so the Runner is best understood as an **orchestrator**: it bridges the web world (Postgres, S3 object store) and the batch world (the scheduler + scratch), and it owns the **retry policy**.

Because HPC and OpenShift share no filesystem, the Runner always stages inputs/outputs to/from **S3** (ADR-0003) regardless of backend. The Runner is the only component that holds backend (HPC/K8s) and storage credentials, and the only one that decides whether a failure should be retried.

## Responsibilities

1. **Lease** queued jobs safely (no two workers grab the same job).
2. **Stage in** — pull input files from the object store onto backend-visible storage (scratch).
3. **Submit** the analysis script to the scheduler with the job's resource request.
4. **Monitor** the backend job to completion.
5. **Stage out** — push output files and logs back to the object store, register them as `job_outputs`.
6. **Classify outcome** — success, transient failure, or permanent failure.
7. **Retry** transient failures with backoff up to `max_attempts`; mark permanent failures `DEAD`.
8. **Update job state** in Postgres at every transition, and record a `JobAttempt` per try.

## Execution backends (pluggable)

The execution target is a pluggable `Scheduler` implementation, chosen per `analysis_type`. The selection between the two backends is deferred to the ADR-0004 assessment (compute requirements + OpenShift offerings); this spec covers how each is driven.

```python
class Scheduler(Protocol):
    def submit(self, script: SubmitSpec) -> SchedulerJobId: ...
    def poll(self, jid: SchedulerJobId) -> SchedulerState: ...
    def cancel(self, jid: SchedulerJobId) -> None: ...
    def fetch_accounting(self, jid: SchedulerJobId) -> ExitInfo: ...
```

### Backend 1 — `KubernetesJobScheduler` (OpenShift)

`submit` creates a Kubernetes `Job` (image = the analysis env, args/env from the recipe, `resources` requests/limits from the job, optional GPU); `poll` watches Job/Pod status; `cancel` deletes the Job; `fetch_accounting` reads the Pod's terminated state/exit code. Inputs are pulled from S3 in an init step into an `emptyDir` scratch; outputs are pushed back to S3. Same platform as the rest of the stack — no cross-cluster networking, and K8s `backoffLimit` provides a base layer of retries beneath the app-level policy below.

### Backend 2 — `SlurmScheduler` (HPC)

For HPC, the integration mechanic (when this backend is in scope) is one of:

| Option | How it submits | Pros | Cons |
|---|---|---|---|
| **Remote via `slurmrestd`** (preferred) | SLURM REST API | Clean API, no CLI scraping | Requires `slurmrestd` enabled + token auth |
| **Remote via SSH** | SSH to a login node, run `sbatch` | Works anywhere SSH is allowed | SSH key mgmt; brittle CLI output parsing |
| **On a login node** | Local `sbatch`/`sacct` daemon | Simplest auth; local scratch | HPC admins may forbid long-lived daemons |

`submit` = `sbatch` (or REST equivalent); `poll`/`fetch_accounting` = `squeue`/`sacct`; inputs/outputs staged from S3 to HPC scratch. Prefer `slurmrestd`, fall back to SSH; see ADR-0004 Checklist C for the cross-cluster prerequisites (network path, credentials, scratch).

Keeping both behind the `Scheduler` interface means orchestration, leasing, retries, and staging below are **backend-agnostic**.

## Job leasing (concurrency-safe)

With Postgres as the source of truth, leasing is a single transactional query — no broker required:

```sql
UPDATE jobs
SET status = 'CLAIMED', leased_by = :worker_id, leased_at = now()
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'QUEUED'
  ORDER BY created_at
  FOR UPDATE SKIP LOCKED
  LIMIT 1
)
RETURNING *;
```

`FOR UPDATE SKIP LOCKED` lets many Runner workers pull from the same queue without stepping on each other. A **lease timeout** (heartbeat `leased_at`) reaps jobs whose worker died mid-flight: a sweeper requeues `CLAIMED`/`RUNNING` jobs whose lease expired.

If lower latency than poll-interval is needed later, add a Redis/`LISTEN-NOTIFY` wake-up so an idle worker reacts immediately instead of waiting for the next poll. Correctness still rests on the SQL lease.

## Execution lifecycle (per attempt)

```
lease job ─► open JobAttempt(attempt_no) ─► stage inputs to scratch
   ─► render job script from analysis_type recipe + parameters/resources
   ─► scheduler.submit() → store scheduler_job_id, status=RUNNING
   ─► poll until terminal (with backoff; honor walltime)
   ─► on COMPLETED:  stage outputs+logs to object store, register job_outputs,
                     status=SUCCEEDED, close attempt(exit_code=0)
   ─► on FAILED:     collect logs, classify, close attempt(exit_code, failure_class)
                     ├─ transient & attempts < max → status=QUEUED (backoff delay)
                     └─ permanent OR attempts exhausted → status=DEAD
```

**Analysis recipes.** Each `analysis_type` maps to a templated job script (the wrapper: module loads / container entrypoint, the actual long-running script invocation, input/output paths). Keep recipes as version-controlled templates so adding an analysis type is a config change, not a code change.

## Retry policy

- **max_attempts** comes from the job (default configurable, e.g. 3).
- **Backoff:** exponential with jitter between attempts (e.g. 1m, 5m, 20m) to avoid hammering a degraded backend.
- **Failure classification** decides retry eligibility:
  - *Transient* → retry: node failure, preemption, scheduler timeout, staging/network I/O error, walltime hit on a flaky node.
  - *Permanent* → no retry: script non-zero exit from bad input/validation, missing/incompatible input file, parameter error.
  - Classification uses exit code + log heuristics + scheduler accounting state. When ambiguous, default to **one** retry then `DEAD` to avoid burning compute on a deterministic failure.
- Every attempt is its own `JobAttempt` row → full retry history for debugging and metrics.

## Staging & data movement

- Inputs: download from object store (presigned GET or SDK) into a per-job scratch directory; verify checksum matches the `files` record before submit.
- Outputs: after success, upload result files + captured stdout/stderr logs back to the object store; create `files` + `job_outputs` records; logs are first-class artifacts so the API can hand users a `GET /jobs/{id}/logs` link.
- Clean up scratch after stage-out (success or permanent failure); keep on transient failure if useful for the retry, subject to scratch quotas.

## Cancellation

The API sets a `cancel_requested` flag (or `CANCELED` intent). The Runner observes it on its next poll/heartbeat, calls `scheduler.cancel()`, cleans up scratch, and moves the job to `CANCELED`. Cancellation must be safe at every stage (pre-submit, running, mid-stage-out).

## Operational concerns

- **Idempotent stage-out:** a worker that dies after compute but before recording outputs must not duplicate output files on retry — key outputs deterministically per `(job_id, attempt_no)` and upsert.
- **Heartbeats & lease reaping** prevent stuck jobs from a crashed worker.
- **Backpressure:** cap concurrent in-flight scheduler submissions per Runner; respect backend queue limits.
- **Observability:** emit metrics for queue depth, time-in-state, retry rate, failure-by-class, backend wait time vs. run time. Structured logs keyed by `job_id`/`attempt_no`.
- **Scaling:** the Runner is horizontally scalable — run N workers; `SKIP LOCKED` makes them coordinate through Postgres. Number of workers is bounded by how many concurrent jobs you want to babysit, not by CPU (the heavy lifting is on the backend).

## Open questions

- Resolve the execution-backend routing per `analysis_type` via the ADR-0004 assessment (and, if HPC is in scope, confirm `slurmrestd` vs. SSH).
- Scratch layout, quotas, and retention — `emptyDir`/ephemeral sizing for K8s pods, or scratch FS on the HPC side.
- Whether very large inputs should bypass S3 and be staged directly backend-side (e.g., already-on-cluster datasets referenced by path).
- Per-`analysis_type` resource defaults and guardrails (max walltime/CPU/GPU a user may request).
