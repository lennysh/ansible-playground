# How the EDA Activation Monitor works

This page walks through a run of [`playbook.yml`](playbook.yml): which EDA API
endpoints it calls, how it decides an activation is healthy, unhealthy, stuck or
looping, what it does about each, and when it notifies. For setup and
day-to-day use, see [README.md](README.md).

## TL;DR

| Step | What happens | API |
|------|--------------|-----|
| 1 | Resolve host and credentials (extra vars → env → AAP credential) | — |
| 2 | Optional: turn `organization_name` into an EDA org id | `GET /api/eda/v1/organizations/?name=` |
| 3 | List **every** activation, following pagination | `GET /api/eda/v1/activations/?page_size=200&page=N` |
| 4 | For each enabled activation in scope, read its recent start history | `GET /api/eda/v1/activations/{id}/instances/` |
| 5 | Sort each activation into a bucket: `healthy` / `unhealthy` / `stuck` / `looping` / `disabled` | — |
| 6 | Restart unhealthy and stuck activations (optionally enable disabled ones) | `POST /api/eda/v1/activations/{id}/restart/` or `/enable/` |
| 7 | Poll each remediated activation until it reports `running` | `GET /api/eda/v1/activations/{id}/` |
| 8 | Build the report; email it if anything was remediated or is looping; fail the job if anything still needs attention | SMTP |

All calls use `ansible.builtin.uri` against the EDA REST API from `localhost`.
Nothing runs on managed hosts.

## Why `uri` and not the `ansible.eda` modules?

`ansible.eda.rulebook_activation_info` / `rulebook_activation` (checked against
collection 2.13) have gaps that matter for a monitor:

| Gap | Effect on a monitor |
|-----|---------------------|
| `rulebook_activation_info` makes **one** GET with no pagination | "Monitor all" silently drops every activation past the first page |
| `rulebook_activation` looks activations up **by name only**; `organization_name` is ignored for `restart` | Duplicate names across orgs fail with "expected one"; the org filter did nothing |
| Module auth comes only from module params or env vars (`AAP_*` / `CONTROLLER_HOST`/`_TOKEN`, not `CONTROLLER_OAUTH_TOKEN`) | `-e aap_token=...` on the CLI was ignored. Inside AAP it works: the current AAP credential type also injects `AAP_HOSTNAME`/`AAP_TOKEN`. |
| No access to `/activations/{id}/instances/` | No way to see restart loops |

Calling the API directly lets the playbook paginate, filter by org id, act on
activation **ids**, and read the start history.

### What about `ansible.platform`?

EDA content is being folded into the certified `ansible.platform` collection
(checked against the public `ansible/ansible.platform` repo, Dec 2026):

| | Latest release (`v2.7.20260930`) | `main` (unreleased) |
|---|---|---|
| EDA modules | none | `rulebook_activation` (restart / enable / disable), `rulebook_activation_copy`, … |
| `rulebook_activation_info` | — | not ported |
| Read-only lookup | `gateway_api`: paginates (`return_all`) and accepts full paths like `/api/eda/v1/activations/` | renamed `platform_api`, adds `service: eda` routing |
| Restart by org / id | — | still looked up **by name only**, with `organization` ignored. A numeric `name` falls back to an id lookup. |
| `?force=true` for `workers offline` | — | not exposed |
| Start history (`/instances/`) | via the lookup only | via the lookup only |

**AAP 2.6 matters here.** This demo must support AAP 2.6+. The 2.6 line of
`ansible.platform` (`2.6.20250924` … `v2.6.20260930`) has **no EDA modules**,
and its `gateway_api` lookup is Gateway-only: it calls `get_endpoint()` under
`/api/gateway/` and its docs say other APIs are unsupported. The EDA-capable
lookup only appears in the 2.7 line. Switching would raise the floor to the
2.7 collection, with no guarantee it's supported against a 2.6 platform.

The 2.7 lookup would fix pagination for the *read* side. But the restart/enable
side keeps the name-only problem and is unreleased, and the lookup adds a
dependency on a certified collection plus a subprocess per call. So the demo
stays on `uri`. Revisit once `ansible.platform` ships the EDA modules with
id/org-aware lookups.

## Authentication

The first non-empty value wins:

| Setting | Sources (in order) |
|---------|--------------------|
| Host | `eda_hostname`, `aap_hostname`, `AAP_HOSTNAME`, `CONTROLLER_HOST`, `TOWER_HOST` |
| Token (Bearer) | `aap_token`, `AAP_TOKEN`, `AAP_OAUTH_TOKEN`, `CONTROLLER_OAUTH_TOKEN`, `CONTROLLER_TOKEN`, `TOWER_OAUTH_TOKEN` |
| Basic auth (used only when there is no token) | `aap_username`/`aap_password`, `AAP_USERNAME`/`AAP_PASSWORD`, `CONTROLLER_USERNAME`/`CONTROLLER_PASSWORD` |
| TLS verification | `aap_validate_certs`, `AAP_VALIDATE_CERTS`, `CONTROLLER_VERIFY_SSL`, default `true` |

In a job template, the **Red Hat Ansible Automation Platform** credential
injects `CONTROLLER_*`, `TOWER_*` and `AAP_*` env vars, plus `aap_hostname` /
`aap_token` / … extra vars, so any of the rows above match.

- A host without a scheme gets `https://`. A trailing `/` is stripped.
- API base is `<host>/api/eda/v1`. On **AAP 2.5+** that's the Platform Gateway
  URL. On **AAP 2.4**, EDA is a separate server, so set `eda_hostname`.
- **Supported platforms:** AAP 2.6+ is the target. Everything used here
  (`/activations/`, `/instances/`, `/restart/`, `/enable/`, `/organizations/`)
  exists in 2.5/2.6 EDA, and AAP 2.4 works via `eda_hostname`. Unknown query
  params like `?force=true` are ignored by older EDA versions that lack them.
- The token needs **read** on activations, plus **restart** / **enable** on any
  activations you want remediated. A Gateway OAuth token for a user with EDA
  admin (or activation-level) rights works.

## Endpoints in detail

### `GET /api/eda/v1/organizations/?name=<org>` (optional)

Called only when `organization_name` is set. The `name` filter is a prefix
match, so the playbook picks the **exact** match client-side and fails if there
isn't one. The org id is then used to keep only activations whose
`organization_id` matches.

### `GET /api/eda/v1/activations/?page_size=200&page=N`

The main poll. The first page returns `count`. The playbook then requests pages
`2..ceil(count / results_per_page)`, sizing pages by however many results the
server actually returned in case it caps `page_size` (eda-server's max is
5000). Fields used:

| Field | Use |
|-------|-----|
| `id` | Target for restart / enable / poll calls |
| `name` | Name filter, report |
| `status` | Health decision (see statuses below) |
| `is_enabled` | Disabled activations are skipped unless `eda_restart_disabled` |
| `status_message` | Shown in the report (e.g. "Has reached the maximum number of restarts.") |
| `restart_count` | Shown in the report (lifetime counter, never reset, so not used for decisions) |
| `restart_policy` | Shown for looping activations |
| `organization_id` | Org scoping |
| `modified_at` | Fallback timestamp for "stuck" when there's no instance history |

### `GET /api/eda/v1/activations/{id}/instances/?page_size=200`

Each **instance** (a `RulebookProcess`) is one start attempt of the
activation's `ansible-rulebook` process. eda-server returns them **newest first**
(`ordering = -started_at`). The playbook counts `started_at` values inside the
last `eda_loop_window_minutes` and keeps the newest one as `last_start`. Only
enabled activations are queried, and only when `eda_loop_detection` is on. If
the call fails, that activation is treated as having no history and the run
carries on.

### `POST /api/eda/v1/activations/{id}/restart/`

Restarts an **enabled** activation. EDA returns `204` on success. Common
failures, all recorded as `result=failed` and included in the email:

| Code | Cause |
|------|-------|
| `403` | Activation is disabled (shouldn't happen, since disabled ones go through `/enable/`) |
| `409` | Activation is `workers offline` on a podman/RPM deployment. Set `eda_force_restart: true` to send `?force=true`, which risks an orphaned container. |
| `400` | Activation is invalid (e.g. missing DE/credential). EDA sets it to `error`. |
| `503` | No healthy EDA activation workers (`WorkerUnavailable`) |

### `POST /api/eda/v1/activations/{id}/enable/`

Used instead of restart for **disabled** activations, only when
`eda_restart_disabled: true`. Enabling also resets EDA's internal
`failure_count`.

### `GET /api/eda/v1/activations/{id}/`

After a successful restart or enable, when `eda_verify_restart: true`, the
playbook polls up to `eda_verify_retries` × `eda_verify_delay` seconds (default
12 × 10 s = 2 min) until `status == running`. If it times out, the outcome is
`result=unverified`. The job output shows a red `fatal` on the poll task
followed by `rescued`. That's expected: the rescue records the last status it
saw.

## Activation statuses

eda-server `ActivationStatus` values and how the monitor treats them by default:

| Status | Default treatment |
|--------|-------------------|
| `running` | healthy |
| `starting`, `pending` | healthy, unless stuck longer than `eda_stuck_minutes` |
| `failed`, `error`, `completed`, `stopped`, `unresponsive`, `workers offline`, `stopping`, `deleting` | unhealthy → restart (if enabled) |

Change the healthy list with `eda_healthy_statuses`. For example, add
`stopping` if you don't want to touch activations that are shutting down.

## Restart loops: what EDA does on its own

From eda-server's `ActivationManager` (setting defaults):

| Situation | EDA behaviour |
|-----------|---------------|
| Process **fails** with `restart_policy: on-failure` or `always` | Restarts after `ACTIVATION_RESTART_SECONDS_ON_FAILURE` (60 s), up to `ACTIVATION_MAX_RESTARTS_ON_FAILURE` (**5**) consecutive failures. After that it stays `failed` with "Has reached the maximum number of restarts." |
| Process **completes** (exits 0) with `restart_policy: always` | Restarts after `ACTIVATION_RESTART_SECONDS_ON_COMPLETE` (**0 s**) with **no limit**, so it loops forever |
| `restart_policy: never` | No automatic restart |
| `starting` / `pending` with no worker capacity | Waits. It can sit there indefinitely |

`failure_count` (internal, not exposed by the API) only resets on **enable** or
on a project-sync auto-restart. A manual `restart` does not reset it. So if a
restarted activation fails again soon, EDA may give up immediately, and the next
monitor run will catch it.

So there are two kinds of "looping":

1. **Bounded failure loop.** EDA retries 5 times in about 5–6 minutes, then
   stops at `failed`. The status check already catches the end state.
2. **Unbounded loop.** An `always` activation whose rulebook keeps exiting, or
   one that keeps getting restarted, cycles `starting → running → completed`.
   It looks healthy most of the time, so a status check alone misses it.

## How the monitor detects loops and stuck activations

| Flag | Rule (defaults) |
|------|-----------------|
| **looping** | ≥ `eda_loop_max_starts` (4) instance starts within the last `eda_loop_window_minutes` (60) |
| **stuck** | status is `starting`/`pending` and the newest instance start (or `modified_at`) is older than `eda_stuck_minutes` (15) |

Timestamps are compared as UTC ISO strings (`YYYY-MM-DDTHH:MM:SS…Z`), which is
the format EDA returns.

## Decision table

Each in-scope activation lands in exactly one bucket, checked top to bottom:

| Bucket | Condition | Action | Counts as a problem? |
|--------|-----------|--------|----------------------|
| `disabled` | `is_enabled: false` | Skip, or `POST /enable/` if `eda_restart_disabled` | Only if the enable fails or isn't verified |
| `unhealthy` | status not in `eda_healthy_statuses` | `POST /restart/` and verify. If it was also looping (e.g. EDA gave up after 5 failures), the report says so. | If the restart fails or isn't verified |
| `looping` | status looks healthy **and** looping | **Alert only, no restart.** EDA is already cycling it, so another restart won't help. Fix the rulebook, DE or credentials. | **Yes** |
| `stuck` | status looks healthy **and** stuck | `POST /restart/` and verify | If the restart fails or isn't verified |
| `healthy` | everything else | none | no |

## Outcomes, email and job status

Each remediation is recorded with an `action` and a `result`:

| `result` | Meaning |
|----------|---------|
| `changed` | API accepted it and it reached `running` (or verification is off) |
| `unverified` | API accepted it but it wasn't `running` before the timeout |
| `failed` | API rejected it (HTTP code and body are in the report) |
| `dry_run` | `dry_run: true`, nothing was sent |

- **Email** is sent when *not* in dry run, `mail_to` and `smtp_host` are set,
  **and** at least one remediation ran (any result) **or** any activation is
  flagged looping. The subject gets `(N need attention)` appended when there are
  problems.
- **Job fails** when `eda_fail_on_problems: true` (the default) and any
  activation is `failed`, `unverified`, or alert-only looping. The failure
  message lists them, so AAP job-template **failure notifications** fire too.
  The failure happens after the report and email, so you still get both.
- A looping activation is reported on **every** scheduled run until it's fixed
  or its starts age out of the window. That's deliberate.

## Tuning notes

- **Schedule vs. window.** With an hourly schedule and a 60-minute window, each
  run sees every start since the last run. If you shorten the schedule, you can
  shorten the window too, but keep `eda_loop_max_starts` above the number of
  restarts the monitor itself could trigger within one window. Each monitor
  restart creates an instance and counts as a start.
- **Weekend outage recovery.** An activation that burned through EDA's 5 retries
  during maintenance is `failed`, so it gets restarted even though it's also
  flagged looping. The next run won't flag it again unless it keeps failing.
- **Many activations.** Verification is sequential. Worst case adds
  `retries × delay` per remediated activation, so lower it if you expect mass
  restarts.
- **API cost per run:** 1 org lookup (optional) + `ceil(count/200)` list pages
  + 1 instances call per enabled in-scope activation + 1 POST and up to
  `eda_verify_retries` GETs per remediation.
