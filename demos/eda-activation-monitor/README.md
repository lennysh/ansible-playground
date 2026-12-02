# demos/eda-activation-monitor — Watch and restart EDA rulebook activations

Customer scenario: Azure (or other) platform maintenance stops Event-Driven Ansible
**rulebook activations** overnight or over a weekend. Nobody notices until Monday.
This demo is a **scheduled Controller job** that:

1. Lists activations through the EDA REST API (all, or a surveyed name list,
   optionally scoped to one organization), following pagination
2. Treats enabled activations whose status is not healthy (`running` / `pending` /
   `starting` by default), **or** that have sat in `starting`/`pending` too long,
   as needing remediation
3. Restarts them (`POST /api/eda/v1/activations/{id}/restart/`) and waits until
   they report `running`
4. Reads each activation's start history to catch **restart loops**. An
   activation with `restart_policy: always` whose rulebook keeps exiting is
   restarted by EDA forever and looks healthy most of the time. These are
   reported rather than restarted.
5. Emails a status report **only when remediations ran or a loop was found**, and
   fails the job if anything still needs attention. Healthy-only runs stay quiet.

**How it works, endpoint by endpoint, plus EDA's own restart limits:** see
[HOW_IT_WORKS.md](HOW_IT_WORKS.md).

```mermaid
flowchart LR
  SCH["AAP schedule"] --> JT["Demo | EDA Activation Monitor"]
  JT --> LIST["GET /activations/ (all pages)"]
  LIST --> HIST["GET /activations/{id}/instances/"]
  HIST --> DEC{"Classify"}
  DEC -->|"healthy"| OK["Report only"]
  DEC -->|"unhealthy / stuck"| RST["POST restart + poll until running"]
  DEC -->|"looping, status looks fine"| ALERT["Alert only"]
  RST --> MAIL{"Remediated or looping?"}
  ALERT --> MAIL
  MAIL -->|"yes + SMTP configured"| SMTP["community.general.mail"]
  MAIL -->|"no"| QUIET["No email"]
  SMTP --> FAIL{"Anything still broken?"}
  QUIET --> FAIL
  FAIL -->|"yes"| JOBFAIL["Job fails: AAP notifications fire"]
  FAIL -->|"no"| JOBOK["Job succeeds"]
```

## Requirements

| Need | Notes |
|------|--------|
| AAP 2.5+ Platform Gateway (or AAP 2.4 EDA server via `eda_hostname`) | OAuth token preferred; basic auth is used only when no token is set |
| Token permissions | Read activations; restart/enable on the ones you want remediated |
| `community.general` | `mail` module for SMTP notifications (no `ansible.eda` collection needed) |
| Existing rulebook activations | Something to monitor (see [eda-playground](https://github.com/lennysh/eda-playground)) |

## How to run (CLI)

```bash
cd demos/eda-activation-monitor
ansible-galaxy collection install -r collections/requirements.yml

export AAP_HOSTNAME=https://aap.example.com
export AAP_TOKEN='...'   # OAuth token (CONTROLLER_HOST / CONTROLLER_OAUTH_TOKEN also work)

# All activations; dry-run (no restart, no email)
ansible-playbook playbook.yml -e dry_run=true

# Selected names + live restart + email on changes
cp vars/eda_activation_monitor.example.yml vars/eda_activation_monitor.yml
# edit names / SMTP / mail_to
ansible-playbook playbook.yml -e @vars/eda_activation_monitor.yml
```

## Ansible Automation Platform

After project sync, run **Playground | Apply CaC** and select **EDA Activation Monitor**.
That creates:

| Object | Name |
|--------|------|
| Job template | **Demo \| EDA Activation Monitor** |
| Schedule | **Demo \| EDA Activation Monitor \| Hourly** (hourly UTC; edit as needed) |

Attach the playground **AAP Credential** (token). Inventory is localhost.

### Survey / extra vars

| Variable | Purpose |
|----------|---------|
| `activation_names_text` | Blank = all activations; otherwise one name per line (commas OK) |
| `organization_name` | Optional: only activations in this EDA organization |
| `dry_run` | `true` / `false` — report only |
| `eda_restart_disabled` | Also enable intentionally disabled activations |
| `mail_to` / `mail_from` / `mail_subject` | Notification recipients (email only when remediated / looping) |
| `smtp_host` / `smtp_port` / `smtp_username` / `smtp_password` | SMTP relay |
| `smtp_use_tls` | STARTTLS (default `true`) |

Extra vars only (not in the survey; defaults shown):

| Variable | Default | Purpose |
|----------|---------|---------|
| `eda_healthy_statuses` | `[running, pending, starting]` | Statuses that are left alone |
| `eda_verify_restart` / `eda_verify_retries` / `eda_verify_delay` | `true` / `12` / `10` | Poll until `running` after restart |
| `eda_loop_detection` | `true` | Read start history to detect loops |
| `eda_loop_window_minutes` / `eda_loop_max_starts` | `60` / `4` | ≥ N starts in the window = looping |
| `eda_stuck_minutes` | `15` | `starting`/`pending` longer than this = stuck → restart |
| `eda_force_restart` | `false` | Send `?force=true` (restart `workers offline` on podman installs) |
| `eda_fail_on_problems` | `true` | Fail the job when anything still needs attention |
| `smtp_use_ssl` | `false` | Implicit TLS (port 465); takes precedence over `smtp_use_tls` |
| `eda_hostname` | — | AAP 2.4: standalone EDA server URL |

### Schedule

CaC creates an **hourly** schedule so weekend Azure maintenance windows are
caught within about an hour. Tighten (e.g. every 15 minutes) or restrict to
weekends in the UI under the job template’s **Schedules** tab, or edit
`rrule` in [`aap-playground-setup/vars/schedules.yml`](../../aap-playground-setup/vars/schedules.yml).

### Email behaviour

| Situation | Email? |
|-----------|--------|
| All monitored activations healthy | No |
| Dry run | No |
| Restart / enable succeeded, failed, or didn't reach `running` | Yes (if `mail_to` + `smtp_host` set) |
| Restart loop detected | Yes, on every run until it stops looping |
| Changes made but SMTP not configured | No — debug notes the skip |

### Job status

The job **fails** (after the report and email) when a remediation failed, a
restarted activation wasn't `running` within the verify window, or an
activation is looping. Attach an AAP failure notification to the job template
to get alerted even without SMTP. Set `eda_fail_on_problems: false` to always
succeed.

## Layout

```text
demos/eda-activation-monitor/
├── README.md
├── HOW_IT_WORKS.md          # endpoints, decision logic, EDA restart behaviour
├── playbook.yml
├── playbook-aap.yml
├── collections/requirements.yml
├── tasks/remediate_one.yml
├── templates/report.txt.j2
└── vars/eda_activation_monitor.example.yml
```

## Related

- [eda-playground](https://github.com/lennysh/eda-playground) — sample rulebooks / activations
- [HOW_IT_WORKS.md](HOW_IT_WORKS.md) — API endpoints and decision logic
- [eda-server](https://github.com/ansible/eda-server) — `ActivationManager` restart policy / limits
