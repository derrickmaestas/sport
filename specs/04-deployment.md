# Deployment Options Spec

**Status:** Draft for review — **OpenShift** is the assumed platform
**Last updated:** 2026-06-18
**Related:** [ADR-0003 Storage](./adr/ADR-0003-storage-backend.md) · [ADR-0004 Execution backend](./adr/ADR-0004-execution-backend.md)

The team runs on **OpenShift**, so the baseline below is OpenShift-native; the cloud-managed and PaaS options later in this doc are alternatives kept for reference, not the current direction.

## What has to be placed

| Piece | Nature | OpenShift placement |
|---|---|---|
| **Frontend (HTMX)** | Server-rendered app behind the auth gateway | Deployment (or served by the same FastAPI stack). Stateless. |
| **API (FastAPI)** | Stateless HTTP service | Deployment + Service + Route, behind the internal gateway. Horizontally scalable. |
| **Runner** | Long-lived orchestrator | Deployment. Drives the execution backend via the `Scheduler` protocol. |
| **Execution backend** | Where jobs actually run | **In-cluster K8s Jobs** and/or **external HPC/SLURM**, per `analysis_type` (ADR-0004). |
| **Postgres** | Stateful, source of truth + job queue | Operator (CloudNativePG / CrunchyData) or managed. |
| **Object store (S3)** | Large blobs | OpenShift Data Foundation (Ceph RGW) or MinIO; cloud S3 if available (ADR-0003). |
| *(optional)* **Redis** | Cache / notify / rate-limit | Only if/when you add low-latency dispatch. |

**The deciding factor is now the execution backend, not an HPC network path.** If jobs run as in-cluster K8s Jobs, everything lives in OpenShift with no cross-cluster networking at all. Only if some `analysis_type` routes to HPC do you need a network path (VPN/peering/bastion) to the cluster's submit interface (`slurmrestd`/SSH) — see ADR-0004 Checklist C. Either way, since OpenShift and HPC share no filesystem, compute stages files in/out from S3.

## Baseline — OpenShift-native (recommended)

Everything as OpenShift workloads in one cluster:

- **Frontend + API:** Deployments behind the internal auth gateway (the API can also serve the HTMX templates, collapsing to one deployable).
- **Postgres:** an operator (CloudNativePG or CrunchyData PGO) for HA, backups, and PITR — replaces the prototype's SQLite.
- **Object store:** OpenShift Data Foundation (Ceph RGW) or a MinIO deployment for S3; one bucket (or prefix) per environment.
- **Runner:** a Deployment that leases jobs from Postgres and drives the execution backend.
- **Execution backend:** start with `KubernetesJobScheduler` creating in-cluster Jobs if the workload is single-node/containerizable; add `SlurmScheduler` for any `analysis_type` that needs HPC (ADR-0004). The Runner needs RBAC to create/watch `Job` objects in a dedicated namespace, with `ResourceQuota`/`LimitRange` headroom for job pods.

- **Pros:** one platform, no cross-cluster networking when running K8s Jobs, native retries (`backoffLimit`), unified logging/monitoring, likely no new infra (Postgres operator + ODF/MinIO are common on OpenShift).
- **Cons:** OpenShift must have capacity/node types for the compute (see ADR-0004 Checklist B); heavy multi-node/GPU jobs may still need HPC.
- **Best when:** the analysis workload fits OpenShift nodes — the expected common case here.

The remaining options are alternatives for non-OpenShift contexts, kept for reference.

## Option 1 — Cloud-managed (AWS/GCP)

Frontend on CloudFront/Cloud CDN; API on ECS Fargate / Cloud Run; Postgres on RDS / Cloud SQL; object store S3 / GCS; Runner on a small ECS service or VM with a network path (VPN/Direct Connect/peering) to the HPC site.

- **Pros:** least ops, managed backups/HA, easy autoscaling for the API, pay-as-you-go.
- **Cons:** cost at scale; the Runner→HPC link needs deliberate network setup (VPN/peering) if the cluster is on-prem; data egress between cloud object store and on-prem HPC can be slow/expensive.
- **Best when:** the team is small, you want minimal infra work, and either the HPC is cloud-accessible or you can stand up a VPN.

## Option 2 — Containers / Kubernetes

All three services as containers; Postgres via an operator or managed; MinIO or cloud object store; Runner as a Deployment with credentials/route to HPC.

- **Pros:** portable, one control plane, fine-grained scaling, runs on-prem near the HPC (low-latency staging) or in cloud.
- **Cons:** highest ops burden; you own upgrades, networking, secrets, storage classes.
- **Best when:** you already run k8s, or you need the Runner co-located on-prem with the cluster for fast data staging and tight network coupling.

## Option 3 — PaaS (Render / Fly.io / Railway)

Frontend static site + API web service + Runner as a background worker, managed Postgres add-on, object store via S3/Backblaze.

- **Pros:** fastest to ship; built-in workers, TLS, deploys; minimal config.
- **Cons:** fewer knobs; reaching an on-prem HPC from a PaaS worker may require an outbound VPN/tunnel that the platform may not cleanly support; less control over networking.
- **Best when:** prototyping, or the HPC submit interface is reachable over the public internet / a tunnel.

## Execution-backend placement (cross-cutting)

This follows directly from ADR-0004:

- **K8s Jobs (in-cluster):** no separate placement — the Runner creates Job pods in OpenShift. No network path, no scratch filesystem to manage beyond ephemeral pod storage. Simplest topology.
- **HPC/SLURM (external):** only for `analysis_type`s routed there. The Runner deploys in OpenShift and reaches the cluster via `slurmrestd` (preferred) or SSH; you must establish a secure network path (VPN/peering/bastion) plus credential management, and stage to HPC scratch.

**Data-gravity note:** because OpenShift and HPC share no filesystem, large inputs are copied to compute either way. Keep the object store close to where jobs run (in-cluster ODF/MinIO for K8s Jobs) so staging doesn't dominate job latency.

## Recommendation

Lead with the **OpenShift-native baseline** above. Start simpler than you think you need: one environment, an operator-run Postgres, ODF/MinIO for S3, one API replica, one Runner worker, DB-backed queue (no broker), and the `KubernetesJobScheduler` if the workload fits. Add the `SlurmScheduler`, autoscaling, a notify channel, and multi-environment promotion once the core flow works end to end and the ADR-0004 assessment confirms routing.

## Environments & CI/CD (baseline)

- **Environments:** `dev` → `staging` → `prod`, each with isolated Postgres + object-store bucket prefix.
- **Containers:** build API and Runner images in CI; tag by commit; push to a registry.
- **Migrations:** Alembic runs as a gated step before API rollout.
- **Secrets:** backend (K8s RBAC / HPC SSH or `slurmrestd` tokens) and storage creds live only with the Runner, via OpenShift Secrets — never in the frontend or client.
- **Config:** 12-factor env vars; per-environment S3 bucket/prefix, DB URL, gateway/token settings, execution routing.

## Open questions

1. Execution backend per `analysis_type` — run the ADR-0004 assessment (compute requirements + OpenShift node types/capacity).
2. S3 source on OpenShift — ODF (Ceph RGW) vs. a MinIO deployment vs. an existing cloud bucket (ADR-0003).
3. Postgres — operator (CloudNativePG/CrunchyData) vs. managed instance; HA/SLA expectations.
4. If any type routes to HPC: network path (VPN/peering/bastion) and `slurmrestd` vs. SSH (ADR-0004 Checklist C).
5. Gateway specifics — header name + token TTL (ADR-0002).
