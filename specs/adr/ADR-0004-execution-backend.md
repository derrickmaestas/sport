# ADR-0004: Execution backend — pluggable Scheduler (Kubernetes Jobs vs HPC/SLURM)

**Status:** Proposed — backend selection **deferred** pending the assessment below
**Date:** 2026-06-18
**Deciders:** Backend/Runner owners, platform/OpenShift owners, HPC admins, analysis-domain engineers
**Related:** [03-runner.md](../03-runner.md), [04-deployment.md](../04-deployment.md), [ADR-0003 — storage backend](./ADR-0003-storage-backend.md)

## Context

The Runner executes long-running engineering analysis jobs. Two execution targets are on the table:

- **HPC / SLURM** — submit scripts to an external cluster (via `slurmrestd` or SSH).
- **OpenShift pods** — run each job as a Kubernetes `Job`, on the same platform as the rest of the system.

We **cannot choose yet**: we don't currently know (a) the compute requirements of the analysis jobs, or (b) what the OpenShift cluster offers in capacity and node types. Rather than guess, this ADR fixes the **architecture** (a pluggable backend) and provides a **decision framework** — two assessment checklists and a decision tree — to select the default once the facts are gathered.

Two relevant facts are already settled: HPC and OpenShift **do not share a filesystem** (so either backend stages files from S3 — see ADR-0003), and the Runner already defines a `Scheduler` abstraction (see `03-runner.md`).

## Decision

1. **Make the execution backend pluggable** behind the existing `Scheduler` protocol, with two implementations:
   - `KubernetesJobScheduler` — creates/monitors OpenShift `Job` objects.
   - `SlurmScheduler` — submits/polls via `slurmrestd` (preferred) or SSH.
2. **Select the backend per `analysis_type`, not globally.** Because the backend is pluggable and jobs already carry an `analysis_type`, routing can be a config attribute on each type. This allows a mixed estate (light jobs on OpenShift, heavy multi-node jobs on HPC) and a gradual migration either direction.
3. **Defer the default-backend choice** until the assessment is complete; record the outcome by updating this ADR's status and the routing config.

```python
# already in 03-runner.md
class Scheduler(Protocol):
    def submit(self, script: SubmitSpec) -> SchedulerJobId: ...
    def poll(self, jid: SchedulerJobId) -> SchedulerState: ...
    def cancel(self, jid: SchedulerJobId) -> None: ...
    def fetch_accounting(self, jid: SchedulerJobId) -> ExitInfo: ...

# routing: analysis_type -> scheduler name, resolved at lease time
EXECUTION_ROUTING = { "stress_solve": "slurm", "thumbnail": "k8s", ... }
```

## Assessment to run before choosing

### Checklist A — Characterize the compute (per `analysis_type`)

For each analysis type, answer:

- [ ] **Parallelism model:** single-process, single-node multi-core, or **multi-node MPI** (tightly coupled)?
- [ ] **Interconnect:** does it need a low-latency fabric (InfiniBand/RDMA) for MPI, or is loosely-coupled fine?
- [ ] **Cores / memory per run:** typical and peak CPU count and RAM. Big-memory (>~hundreds of GB)?
- [ ] **Accelerators:** GPU required? Which kind / how many?
- [ ] **Walltime:** minutes, hours, or days? Tolerance for being preempted/rescheduled?
- [ ] **Software packaging:** can it run in a container image, or does it depend on host modules / a tuned HPC software stack?
- [ ] **Licensing:** commercial solver tied to an HPC license server / specific hosts?
- [ ] **Data size:** input/output volume per run (affects stage-in/out from S3 regardless of backend).
- [ ] **Concurrency:** how many runs in flight at peak?

### Checklist B — Assess the OpenShift offering

- [ ] **Node types available:** max cores/RAM per node; any GPU nodes; any big-memory nodes?
- [ ] **Aggregate capacity & autoscaling:** can the cluster absorb peak concurrent jobs without starving the API/UI? Is cluster autoscaling enabled?
- [ ] **Job/Pod policies:** are `Job` objects, appropriate quotas, and `LimitRange`/`ResourceQuota` headroom available for large pods?
- [ ] **Long-running pods:** node maintenance/eviction cadence — can a pod run for the required walltime without forced rescheduling?
- [ ] **MPI support:** is the MPI Operator (or similar) available, and is the interconnect adequate? (Usually **not** competitive with HPC for tightly-coupled MPI.)
- [ ] **GPU operator / device plugins:** present and supported, if GPUs are needed?
- [ ] **Registry & images:** can analysis environments be containerized and stored in the internal registry?
- [ ] **Cost/ownership:** who pays for and operates the compute nodes vs. the shared HPC?

### Checklist C — Cross-cluster (only if HPC is in scope)

- [ ] **Submit interface:** is `slurmrestd` exposed (preferred), or only SSH?
- [ ] **Network path:** route from OpenShift to the cluster (VPN/peering/bastion)?
- [ ] **Credentials:** service identity for submission; secret management on the Runner.
- [ ] **Scratch:** layout, quota, and retention for staged inputs/outputs on the HPC side.

## Decision tree

```
For each analysis_type:

1. Multi-node MPI / needs low-latency interconnect (InfiniBand/RDMA)?
   ├─ YES ─► Needs hardware OpenShift lacks → ROUTE TO HPC (SLURM)
   └─ NO  ─► continue

2. Needs GPU / big-memory / licensed-solver host that OpenShift cannot provide?
   ├─ YES ─► Does OpenShift actually offer it (Checklist B)?
   │         ├─ NO  ─► ROUTE TO HPC (SLURM)
   │         └─ YES ─► continue
   └─ NO  ─► continue

3. Containerizable AND fits an OpenShift node's cores/RAM?
   ├─ NO  ─► ROUTE TO HPC (SLURM)
   └─ YES ─► continue

4. Walltime tolerable under OpenShift eviction/maintenance, AND cluster
   has capacity for peak concurrency without starving API/UI?
   ├─ NO  ─► ROUTE TO HPC (SLURM)  (or expand OpenShift capacity, then revisit)
   └─ YES ─► ROUTE TO OPENSHIFT (Kubernetes Job)
```

Rule of thumb: **single-node, containerizable, fits-the-cluster jobs → OpenShift pods**; **multi-node MPI / GPU / big-memory / licensed / very-long jobs → HPC**. If every analysis type lands on the same side, run a single backend and keep the other implementation dormant.

## Options Considered

### Option 1: OpenShift Kubernetes Jobs only
**Pros:** one platform; no cross-cluster networking, SSH, or `slurmrestd`; native `backoffLimit` retries; containerized/reproducible envs; clean S3 stage-in/out; same-platform logging/observability.
**Cons:** poor at tightly-coupled multi-node MPI; bounded by OpenShift node sizes and cluster capacity; long pods exposed to eviction/maintenance; may require buying/operating heavy compute nodes.

### Option 2: HPC / SLURM only
**Pros:** built for long batch jobs, huge scale, specialized hardware (big-mem/GPU/InfiniBand), and licensed solvers; fair-share queuing.
**Cons:** cross-cluster complexity (network path, credentials, `slurmrestd`/SSH, scratch mgmt); separate platform to integrate and observe; depends on HPC admin policies.

### Option 3: Pluggable, per-`analysis_type` routing (recommended)
**Pros:** right tool per workload; gradual migration either direction; isolates the decision behind one interface; lets us start with whichever fits the common case.
**Cons:** two implementations to build/maintain (can defer the second until needed); routing config to manage; two sets of operational concerns if both are active.

## Trade-off Analysis

The honest position is that we lack the inputs to pick a default, but we do **not** lack the inputs to pick an **architecture**. A pluggable `Scheduler` with per-type routing makes the eventual choice cheap and reversible, and matches the realistic possibility that the workload is mixed. OpenShift-pod execution is materially simpler to operate (no cross-cluster anything, native retries, one platform) and is the better default **if** the jobs are single-node and containerizable; HPC remains necessary for tightly-coupled MPI, specialized hardware, or licensed solvers. The decision tree converts the two unknowns (compute needs, OpenShift offerings) into a deterministic routing per analysis type once the checklists are filled in.

## Consequences

Easier: the choice can be made on evidence, later, without rework; mixed workloads are supported; starting with one backend doesn't preclude the other.
Harder / accepted: maintaining two scheduler implementations if both are needed; a small routing/config surface; two operational footprints when both are active.
Revisit: when the assessment completes (set this ADR's default and routing), and whenever a new `analysis_type` is added (run it through the decision tree).

## Action Items

1. [ ] Fill in **Checklist A** with the analysis-domain engineers (per `analysis_type`).
2. [ ] Fill in **Checklist B** with the OpenShift/platform team (node types, capacity, GPU/MPI operators).
3. [ ] If any type routes to HPC, fill in **Checklist C** (submit interface, network path, scratch).
4. [ ] Run each `analysis_type` through the decision tree; record routing in `EXECUTION_ROUTING`.
5. [ ] Implement the backend that the common case needs first (`KubernetesJobScheduler` or `SlurmScheduler`); stub the other behind the `Scheduler` protocol.
6. [ ] Update this ADR's status with the chosen default and reconcile `03-runner.md` / `04-deployment.md`.
