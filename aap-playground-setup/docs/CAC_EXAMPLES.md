# CaC examples (in-repo)

Canonical samples for Ansible Automation Platform Config-as-Code live under
[`vars/`](../vars/). Copy and extend these files when adding demos — do not
reach outside this repository for patterns.

Seed / clickops steps (org Galaxy credential, project, Setup JT):
**[CLICKOPS_GUIDE.md](CLICKOPS_GUIDE.md)**

## Object → sample file

| Object type | Variable key | Sample file | Notes |
|-------------|--------------|-------------|-------|
| Naming / SCM constants | *(facts)* | [`vars/bootstrap.yml`](../vars/bootstrap.yml) | Org name, project URL, credential/EE names, always-on + `playground_demo_deps` |
| Demo catalog (survey → JTs / WJTs) | `playground_demo_catalog` | [`vars/demo_catalog.yml`](../vars/demo_catalog.yml) | Keys are Setup survey choices; values list `job_templates` and optional `workflows` |
| Organization | `aap_organizations` | [`vars/organizations.yml`](../vars/organizations.yml) | Always applied |
| Inventory | `controller_inventories` | [`vars/inventories.yml`](../vars/inventories.yml) | Filtered by selected demos (localhost always) |
| Host | `controller_hosts` | [`vars/hosts.yml`](../vars/hosts.yml) | Filtered with inventories; `ansible_connection: local`; `!unsafe` for runtime Jinja host vars |
| Group | `controller_groups` | [`vars/groups.yml`](../vars/groups.yml) | Filtered with inventories; `hosts:` list (e.g. `ee_builders` for EE Builder) |
| Project | `controller_projects` | [`vars/projects.yml`](../vars/projects.yml) | Playground repo always (`playground_always_projects`); others only when a selected JT uses them; `scm_update_on_launch: true` |
| Credential type | `controller_credential_types` | [`vars/credential_types.yml`](../vars/credential_types.yml) | Filtered to types used by kept credentials; `!unsafe` injectors |
| Credential | `controller_credentials` | [`vars/credentials.yml`](../vars/credentials.yml) | Filtered by selected demos (AAP credential always); `state: exists` |
| Instance group (container group) | `controller_instance_groups` | [`vars/instance_groups.yml`](../vars/instance_groups.yml) | Kept when a selected JT lists it in `instance_groups`; its `credential` is kept too and attached in a second pass (dispatch creates instance groups before credentials); `pod_spec_override` from a bootstrap var |
| Execution environment | `controller_execution_environments` | [`vars/execution_environments.yml`](../vars/execution_environments.yml) | Filtered by selected demos |
| Job template + survey | `controller_templates` | [`vars/job_templates.yml`](../vars/job_templates.yml) | Setup JT + selected `Demo \| …` surveys |
| Workflow job template + survey | `controller_workflows` | [`vars/workflow_job_templates.yml`](../vars/workflow_job_templates.yml) | Created when parent demo lists `workflows:` in `demo_catalog.yml` |
| Schedule | `controller_schedules` | [`vars/schedules.yml`](../vars/schedules.yml) | Created when parent demo lists `schedules:` in `demo_catalog.yml` |

## Survey patterns in `job_templates.yml`

| Pattern | Example JT |
|---------|------------|
| Optional seed survey (first create only) | `Playground \| Apply CaC` → Machine / Satellite / offline token / EE registry |
| Demo multiselect (skip unselected demos + unused deps) | `Playground \| Apply CaC` → `playground_demos` (keys in `vars/demo_catalog.yml`) |
| Password (masked secret) | `Demo \| AAP Survey PEM Key` → `survey_pem_key` |
| Textarea | `Demo \| Hosts Advanced` → `host_limit` |
| Multiple choice / true-false | `Demo \| When`, Kerberos demos |
| Multiselect | `Demo \| AAP Connectivity` → suites |
| Integer defaults | `Demo \| Forks and Async` — use YAML ints (`12`, not `"12"`) |
| No survey | `Demo \| Ansible Filters`, `Demo \| Strategy Free` |
| No survey + ask tags / skip tags | `Demo \| Tags` — `ask_tags_on_launch` + `ask_skip_tags_on_launch` for `always` / `never` scenarios |
| No survey + privilege escalation | `Demo \| Local Facts` — `become_enabled: true` for `/etc/ansible/facts.d` (Part 1); Part 2 uses `/tmp` without become |
| Custom EE + ask inventory | `Demo \| GMSA WinRM`, `Demo \| Kerberos WinRM`, `Demo \| WinRM vs PSRP` |
| Custom credential on JT | Download Collection (Offline Token), Satellite, VMware Survey Options |
| Offline token + create/update surveys | `Demo \| Support Assist \| …` (product/severity, case_id, OCP must-gather / OCP SOS fields) |
| Ask inventory + limit | `Demo \| Support Assist \| SOS Report (RHEL) \| …` |
| Offline token + AAP credential | `Demo \| Support Assist \| AAP API Gather \| …` |
| AAP credential + textarea project list | `Demo \| Project Sync Collections` |
| Playbook from another project + custom EE + group-targeted inventory + container group | `Demo \| EE Builder \| Build EE` — project *Ansible EE Playground*, `ee-builder-rhel9` EE, `ee_builders` group, multiplechoice from `playground_ee_builder_definitions`, `instance_groups` → OpenShift user-namespace container group ([`openshift/`](../openshift/README.md)) |
| VMware credential + textarea vCenter list | `Demo \| VMware Survey Options` |
| VMware gather → refresh provision JT survey | `Demo \| VMware Survey Options` → `Demo \| VMware Provision Survey` |
| WJT + API set/reset JT verbosity | `Demo \| WJT Verbosity` — workflow `extra_vars` hold targets; Manage Verbosity JT is reusable; node `extra_data` sets mode — see [`demos/wjt-verbosity/`](../../demos/wjt-verbosity/README.md) |
| WJT + facts.d patch lease (always-node cleanup) | `Demo \| Patch Window \| Host Patch` / `App Patch` — **AAP-only**; shared Work + Release JTs; `lock_id` is `tower_workflow_job_id` so Release does not treat this run as a foreign lock; workflow `extra_vars` set `patch_lock_owner` and default `patch_lock_ttl_minutes` (60 vs 20); Work `--always-->` Release — see [`demos/patch-window-lock/`](../../demos/patch-window-lock/README.md) |
| Schedule + EDA API restart + conditional email | `Demo \| EDA Activation Monitor` — hourly schedule; EDA REST API list/restart via `uri` with restart-loop detection; SMTP email only when remediations applied or loops found — see [`demos/eda-activation-monitor/`](../../demos/eda-activation-monitor/README.md) |

## Demo selection → supporting objects

`playbook.yml` applies **org / project / Setup JT** every run, then only the
objects needed by the selected demos:

1. **Derive** from each selected JT: `credentials`, `inventory`,
   `execution_environment`, `project`.
2. **Always** include `playground_always_credentials` /
   `playground_always_inventories` / `playground_always_projects` (AAP
   credential + localhost inventory + this repo's project). Hosts and groups
   follow their inventory.
3. **Merge** optional extras from `playground_demo_deps` in
   [`vars/bootstrap.yml`](../vars/bootstrap.yml) (rare — only for deps not on
   the JT).
4. **Credential types** follow the credentials that remain (plus any types
   listed under `playground_demo_deps`).

Unselected demos skip create; existing objects are **not** deleted.

## Adding a new AAP demo

1. Add `demos/<name>/playbook-aap.yml` (+ README survey docs).
2. Append a `Demo | …` entry to `vars/job_templates.yml` (copy the closest pattern above). Attach any credentials / inventory / EE the demo needs on that JT.
3. Add or extend an entry in `vars/demo_catalog.yml` (`job_templates:` and optional `workflows:` / `schedules:`).
4. Extend `vars/credentials.yml` / `credential_types.yml` / inventories / EEs / `schedules.yml` if the demo needs **new** object types (selection filtering picks them up from the JT or catalog).
5. Only if something must exist but is **not** on the JT, add an entry under `playground_demo_deps` in `vars/bootstrap.yml` (key = catalog demo name).
6. Re-run **Playground | Apply CaC** after project sync.
