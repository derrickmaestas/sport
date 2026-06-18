# Frontend Component Spec

**Status:** Draft for review — recommended stack: HTMX + FastAPI templates
**Last updated:** 2026-06-18

## Role

The Frontend is the web UI through which users manage files and FileSets, submit and configure analysis jobs, monitor long-running execution, and retrieve results. It is a pure client of the API — it holds no business logic that isn't also enforced server-side, and it never talks to the object store or Runner directly except through presigned URLs the API provides.

## Constraints driving the choice

Two constraints dominate the stack decision:

1. **Team skills & deployment:** the users/maintainers are engineers comfortable in Python but not in a JS/TS toolchain. The frontend must deploy centrally (one URL, no per-machine install) — ruling out a packaged desktop app (PySide/PyQt) whose distribution and update burden isn't worth it here.
2. **Gateway auth with short-lived tokens:** the app sits behind an internal API gateway that injects a **short-lived bearer token** into the request header on every request; the frontend reads it and forwards it to the API. This requires a **request-per-interaction** model so each action carries a fresh token. Frameworks that run the session over a long-lived websocket (Streamlit, NiceGUI) only see the token at connection time and would hold a stale, expired token mid-session — so they are **not suitable here**.

## Stack options

| Option | Fit for our constraints | Notes |
|---|---|---|
| **HTMX + FastAPI templates** (recommended) | Strong — pure Python, request-per-interaction, central deploy | Each interaction is a fresh gated HTTP request → always-current token. Can be served by the same FastAPI stack. Minimal JS. |
| **React + Vite + TypeScript SPA** | Strong on auth, weak on team fit | Each `fetch()` is a fresh gated request, so token freshness is fine — but reintroduces the JS/TS toolchain the team wants to avoid. The "scale-up later" option. |
| **Streamlit / NiceGUI** | Poor | Pure Python and quick to build, but websocket session holds the token from connect time only → breaks with short-lived/rotated tokens. Viable *only* if tokens were long-lived (they are not). |
| **PySide / PyQt desktop** | Poor | Native distribution + per-machine updates; deployment burden not justified for an internal tool. Reconsider only for heavy local-filesystem/offline needs. |

**Recommendation:** **HTMX + server-rendered FastAPI templates** (Jinja). It satisfies both constraints directly: it keeps the team in Python, deploys as a single central web service (optionally the same FastAPI app), and its request-per-interaction model means every action flows through the gateway and carries a fresh token. Job-status updates use HTMX polling (`hx-trigger="every Ns"`) on the job rows — simple and sufficient for a monitoring dashboard. Keep the UI a thin client over the API so it can be swapped for a React SPA later if richer interactivity is ever needed. (See ADR-0002 for the full decision.)

## Core views

1. **Auth** — handled by the gateway (see Authentication below); no login UI to build. The app reads the injected token from the request header and forwards it to the API.
2. **File library** — list, upload (drag-drop), see status (`RESERVED`/`READY`), checksum, size; delete. Upload uses the three-step handshake (reserve → PUT to presigned URL with progress → confirm).
3. **FileSet builder** — create a set, assign each file a role (per the analysis-type manifest), see live validation (required roles satisfied / missing). **Copy** an existing set and tweak it; **edit** entries. This is the unit a job is submitted from (see ADR-0001 / `02-api.md`).
4. **Submit job** — pick `analysis_type` (fetched from `GET /analysis-types`), choose a FileSet, fill parameters via a schema-driven form, optionally set resource hints and `max_attempts`. Validation mirrors the server-side manifest.
5. **Jobs dashboard** — list with live status, filter by status/time, queue position/age, retry counts.
6. **Job detail** — status timeline (the lifecycle state machine), per-attempt history, live logs link, resource request, and output files with download buttons.
7. **Results / downloads** — output artifacts via presigned GET URLs.
8. **(Admin, optional)** — manage analysis-type catalog, view all jobs, quotas.

## Key UX behaviors

- **Large uploads:** upload bytes straight to the object store via the presigned PUT URL with a progress bar and resumable/multipart support for big engineering files. The API only sees metadata. (Note: the file PUT goes directly to the object store, not through the gateway/app.)
- **Live job status:** HTMX polling on job rows/detail (`hx-get` + `hx-trigger="every Ns"`) refreshing from `GET /jobs/{id}` and the list. Each poll is a fresh gated request, so it naturally carries a current token. If the API later ships `/jobs/{id}/events` (SSE), swap the detail view to it; the row-polling model keeps working regardless.
- **Schema-driven forms:** render the parameter form and FileSet role slots from the per-`analysis_type` schema + role manifest the API serves, so adding an analysis type needs no frontend change.
- **Optimistic submit + idempotency:** generate an `Idempotency-Key` per submission attempt so a retried request never double-submits; show the returned `QUEUED` job immediately.
- **Failure transparency:** surface `failure_class`, exit code, and a logs link on failed/dead jobs; offer a one-click manual **retry** (`POST /jobs/{id}/retry`).

## Authentication

The app runs **behind an internal API gateway** that authenticates the user and injects a **short-lived bearer token** into the request header on every inbound request. The frontend does not log users in, store credentials, or refresh tokens — it simply reads the injected header and forwards it as the `Authorization` bearer on its calls to the API.

This is the reason for the request-per-interaction (HTMX/server-rendered) model: because the token is short-lived, every user action must travel as a fresh gated HTTP request so it carries a current token. A websocket-session frontend would capture the token once at connect time and then hold an expired one — hence Streamlit/NiceGUI are excluded.

Open point: confirm the **exact header name** the gateway injects (e.g. `Authorization` vs. a custom `X-Forwarded-Access-Token`) and the token's TTL, so polling intervals stay comfortably under expiry.

## Integration contract

- All data via the API's `/api/v1` REST surface (see `02-api.md`); JSON; gateway-injected bearer token forwarded on every call; RFC-7807 errors rendered as user-friendly messages.
- File bytes only via presigned URLs (direct to object store).
- No direct knowledge of Postgres, the Runner, the object store, or HPC.

## Open questions

- **Gateway header + token TTL** — exact injected header name and token lifetime (drives polling cadence).
- **Topology** — does the browser reach the API directly through the gateway, or only via this frontend app server-side? If direct, the UI never touches the token at all (simplest).
- **CSS/UI kit** — pick a lightweight option (e.g. Pico.css / Tailwind via CDN) for consistency without a build step.
- **Hosting** — serve the HTMX app from the same FastAPI stack vs. a separate service (ties into `04-deployment.md`).
- **Scale-up trigger** — what level of interactivity, if any, would justify moving to a React SPA later.
