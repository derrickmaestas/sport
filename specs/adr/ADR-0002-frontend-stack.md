# ADR-0002: Frontend stack — server-rendered HTMX over a desktop or SPA app

**Status:** Proposed
**Date:** 2026-06-18
**Deciders:** Frontend/API owners, engineering leads
**Related:** [01-frontend.md](../01-frontend.md), [ADR-0001 — FileSets vs. zip](./ADR-0001-file-sets-vs-zip.md)

## Context

We need a UI for users to manage files and FileSets, submit analysis jobs, and monitor long-running execution. The choice is shaped by two hard constraints and one soft one:

1. **Authentication (hard).** The app runs behind an **internal API gateway** that authenticates each request and injects a **short-lived bearer token** into the request header. The frontend reads that token and forwards it to the API. Because the token is short-lived, **every user action must be a fresh HTTP request through the gateway** so it carries a current token. Anything that holds a token for the life of a long-lived connection will drift into using an expired one.

2. **Team & deployment (hard).** The users and maintainers are **engineers fluent in Python but not in a JS/TS build toolchain**. The frontend should deploy **centrally** — one URL, no per-machine install or update process.

3. **Interactivity (soft).** The dominant interactions are forms (upload, build/copy/edit a FileSet, submit a job) and a polling status dashboard. There is no current need for rich client-side state, real-time collaboration, or heavy in-browser visualization.

A team prototype used **PySide/PyQt**; we have also considered **Streamlit/NiceGUI**, a **Vue/React SPA**, and **server-rendered HTMX**.

## Decision

Build the frontend as a **server-rendered web app using HTMX + Jinja templates served by FastAPI**, styled with **Pico.css**, adding **Alpine.js** only where small client-side interactions warrant it. Treat the UI as a thin client over the API so it can be replaced by an SPA later without backend changes.

## Options Considered

Feasibility is judged against the two hard constraints: **(A) short-lived gateway token** and **(B) Python team + central deploy**.

### Option 1: PySide / PyQt desktop app

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium build, High distribution |
| Constraint A (token) | Poor — sits *outside* the gateway; can't use header injection, must do its own auth flow |
| Constraint B (team/deploy) | Poor — native packaging + per-machine updates |
| Team familiarity | High (Python) |

**Feasible? Technically yes, but a poor fit.** The team knows Python, and a desktop app integrates naturally with local files. But it is a client *outside* the gateway, so it gets no injected token — it would have to implement its own OIDC/device-flow login and token refresh, exactly the auth complexity the gateway exists to remove. On top of that, distribution (PyInstaller/briefcase, per-OS builds, signing) and keeping every engineer on a current version is an ongoing chore. **Reconsider only** for genuine heavy local-filesystem or offline requirements.

### Option 2: Streamlit / NiceGUI (Python web)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low |
| Constraint A (token) | **Fails** — websocket session captures the token once at connect; goes stale |
| Constraint B (team/deploy) | Strong — pure Python, central deploy |
| Team familiarity | High |

**Feasible? No, given short-lived tokens.** These are the most Python-friendly and fastest to build, and they deploy centrally — they nail constraint B. But after the initial page load they run the session over a **long-lived websocket**, so the app only sees the gateway-injected header at connection time (`st.context.headers`; NiceGUI's `Request` on a `@ui.page`). With short-lived/rotated tokens the app is soon making API calls with an expired token, and the websocket hides the reconnect needed to refresh it. They would only be viable if tokens were long-lived — **they are not**, so this option is ruled out by constraint A.

### Option 3: SPA — Vue or React

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium–High (build toolchain, separate app) |
| Constraint A (token) | Strong — each `fetch()` is a fresh gated request → current token |
| Constraint B (team/deploy) | Weak — JS/TS toolchain the team doesn't want to own |
| Team familiarity | Low |

**Feasible? Yes, but not preferred now.** An SPA satisfies the auth constraint cleanly: every API call is an independent HTTP request through the gateway, so token freshness is a non-issue, and the browser can even call the API directly through the gateway without the UI ever touching the token. Vue is the gentler learning curve; React has the larger ecosystem. The cost is constraint B — a build pipeline, dependency management, and JS/TS skills the team would have to acquire and maintain for what is, today, a forms-and-dashboard tool. This is the right tool **later**, not now (see "When to move to an SPA").

### Option 4: HTMX + Pico.css (+ Alpine.js if needed) — server-rendered (recommended)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low |
| Constraint A (token) | Strong — request-per-interaction → always-current token |
| Constraint B (team/deploy) | Strong — Python/Jinja, single central service |
| Team familiarity | High (Python; HTML/CSS only on the surface) |

**Feasible? Yes — best fit.** HTMX swaps HTML fragments returned by the server in response to user actions, so **every interaction is a normal HTTP request through the gateway** — the token is always fresh, read from the header in the FastAPI handler and forwarded to the API. It stays in Python (Jinja templates, FastAPI routes), can be served by the **same FastAPI stack**, and deploys as one service. **Pico.css** gives a clean, semantic look with no build step. **Alpine.js** (a ~15 KB script tag, no toolchain) is held in reserve for purely client-side touches — toggles, inline validation, a multi-row FileSet editor — without reaching for a framework. Job status uses HTMX polling (`hx-trigger="every Ns"`), which is sufficient for monitoring and keeps each poll a fresh gated request.

## Trade-off Analysis

The short-lived gateway token is the dominant force. It **eliminates Option 2** (websocket staleness) and adds hidden auth work to **Option 1** (a desktop client must authenticate itself, defeating the gateway's purpose). That leaves the two request-per-interaction options — SPA and HTMX — both of which handle the token cleanly.

Between them, the team/deployment constraint decides it. The UI today is forms plus a polling dashboard, which HTMX handles comfortably while keeping the team in Python and the deployment to a single service. An SPA would impose a JS/TS toolchain and a second deployable for capability the product doesn't yet need. HTMX + Pico is therefore the lowest-friction choice that satisfies both hard constraints, with Alpine.js as a pressure-release valve so a little client-side interactivity never forces a framework decision.

## When to move to an SPA (Vue/React)

Revisit this decision — and treat the API-first design as the thing that makes the switch cheap — when **two or more** of these become true:

- **Rich client state:** multi-step wizards, drag-and-drop reordering, bulk inline editing, or many interdependent widgets where round-tripping each change to the server feels laggy.
- **Real-time needs beyond polling:** live collaborative views or push updates where HTMX polling is too coarse.
- **Heavy in-browser visualization:** interactive plots, 3D/mesh preview of engineering inputs, large client-side data grids.
- **Offline or optimistic UX:** the UI must keep working or feel instant without a server round-trip per action.
- **A second client surface:** a mobile app or external consumers that would share the same API and benefit from a documented client.
- **Frontend specialization:** the team grows to include people who own the JS/TS stack, making the maintenance cost acceptable.

When that day comes, prefer the SPA that matches the team (Vue for a gentler ramp, React for ecosystem), keep the gateway/token model (each `fetch()` stays a fresh gated request), and reuse the unchanged API.

## Consequences

What becomes easier:
- One language (Python) and one deployable; no JS build pipeline.
- Auth is trivial — read the injected header, forward it; no token storage or refresh in the client.
- Fast to build the forms-and-dashboard UI; low onboarding for Python engineers.

What becomes harder / what we accept:
- Rich client-side interactions are limited; complex UI may require Alpine.js sprinkles or, eventually, the SPA migration above.
- Server handles rendering on each interaction (fine at internal-tool scale; watch fragment latency).
- We forgo the desktop app's native local-file integration (acceptable; presigned uploads cover large files).

What we'll revisit:
- The SPA trigger conditions above.
- Exact gateway header name and token TTL (sets polling cadence) — see `01-frontend.md`.

## Action Items

1. [ ] Confirm gateway-injected header name + token TTL.
2. [ ] Stand up the HTMX + Jinja UI within the FastAPI stack; add Pico.css.
3. [ ] Establish the HTMX patterns: fragment responses, `hx-trigger` polling for job status, error rendering.
4. [ ] Introduce Alpine.js only if/when a concrete interaction needs it (FileSet editor is the likely first case).
5. [ ] Record the SPA-migration trigger conditions in the team's tech-radar/backlog for periodic review.
