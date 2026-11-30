# demos/eda-activation-monitor — Watch and restart EDA rulebook activations

Customer scenario: Azure (or other) platform maintenance stops Event-Driven Ansible
**rulebook activations** overnight or over a weekend. Nobody notices until Monday.
This demo is a **scheduled Controller job** that:

1. Lists activations (all, or a surveyed name list)
2. Treats enabled activations whose status is not healthy (`running` / `pending` /
   `starting` by default) as needing remediation
3. Restarts them via `ansible.eda.rulebook_activation` (`restart: true`)
4. Emails a status report **only when remediations were applied** (or failed) —
   healthy-only runs stay quiet

```mermaid
flowchart LR
  SCH[AAP schedule] --> JT[Demo | EDA Activation Monitor]
  JT --> INFO[ansible.eda.rulebook_activation_info]
  INFO --> DEC{Enabled and not healthy?}
  DEC -->|no| OK[Report only]
  DEC -->|yes| RST[restart: true]
  RST --> MAIL{Changes?}
  MAIL -->|yes + SMTP configured| SMTP[community.general.mail]
  MAIL -->|no| QUIET[No email]
```

## Requirements

| Need | Notes |
|------|--------|
| AAP 2.5+ Platform Gateway | `ansible.eda` through Gateway needs an **OAuth token** (username/password is not supported via Gateway) |
| `ansible.eda` ≥ 2.7 | `restart` on `rulebook_activation`; install via project `collections/requirements.yml` or EE |
| `community.general` | `mail` module for SMTP notifications |
| Existing rulebook activations | Something to monitor (see [eda-playground](https://github.com/lennysh/eda-playground)) |

## How to run (CLI)

```bash
cd demos/eda-activation-monitor
ansible-galaxy collection install -r collections/requirements.yml

export AAP_HOSTNAME=https://aap.example.com
export AAP_TOKEN='...'   # OAuth token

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
| `organization_name` | Optional org for restart lookups when names collide |
| `dry_run` | `true` / `false` — report only |
| `eda_restart_disabled` | Also enable intentionally disabled activations |
| `mail_to` / `mail_from` / `mail_subject` | Notification recipients (email only when changes) |
| `smtp_host` / `smtp_port` / `smtp_username` / `smtp_password` | SMTP relay |
| `smtp_use_tls` | STARTTLS (default `true`) |

Healthy statuses default to `running`, `pending`, `starting`. Override with
`eda_healthy_statuses` as a list if your EDA build uses additional transitional
statuses you want to leave alone.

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
| Restart / enable succeeded or failed | Yes (if `mail_to` + `smtp_host` set) |
| Changes made but SMTP not configured | No — job still succeeds; debug notes the skip |

## Layout

```text
demos/eda-activation-monitor/
├── README.md
├── playbook.yml
├── playbook-aap.yml
├── collections/requirements.yml
├── tasks/remediate_one.yml
├── templates/report.txt.j2
└── vars/eda_activation_monitor.example.yml
```

## Related

- [eda-playground](https://github.com/lennysh/eda-playground) — sample rulebooks / activations
- [ansible.eda.rulebook_activation_info](https://docs.ansible.com/projects/ansible-eda/rulebook_activation_info_module.html)
- [ansible.eda.rulebook_activation](https://docs.ansible.com/projects/ansible-eda/rulebook_activation_module.html) (`restart: true`)
