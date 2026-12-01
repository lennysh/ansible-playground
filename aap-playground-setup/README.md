# AAP Playground Setup

Config-as-Code bootstrap for **Lenny's Ansible Playground**. Creates (and later
updates) the AAP organization objects and surveyed job templates needed to run
the demos in this repository.

## First-time setup

Follow the clickops guide to create the seed objects, then launch the Setup job
template once:

→ **[docs/CLICKOPS_GUIDE.md](docs/CLICKOPS_GUIDE.md)**

## Re-run anytime

After you add a new demo (or change surveys / JT definitions under `vars/`),
sync the project and launch:

**Templates → `Playground | Apply CaC` → Launch**

On the survey, use **Demos** to pick catalog entries (each expands to its job
templates and workflow templates). See [`vars/demo_catalog.yml`](vars/demo_catalog.yml).

The playbook is idempotent: existing objects are updated; missing ones are
created. Playground credentials use `state: exists` so re-runs do **not**
overwrite username, host, or secrets you set in the UI after first create.

## Layout

```text
aap-playground-setup/
├── playbook.yml                 # dispatch entry point
├── collections/requirements.yml # infra.aap_configuration
├── extra_vars.example.yml       # optional CLI overrides (Satellite, token, EE, …)
├── docs/
│   ├── CLICKOPS_GUIDE.md        # manual seed steps
│   └── CAC_EXAMPLES.md          # in-repo CaC sample index (copy from vars/)
└── vars/                        # CaC definitions — canonical examples per object type
```

When adding or changing demos, extend `vars/` using the patterns catalogued in
**[docs/CAC_EXAMPLES.md](docs/CAC_EXAMPLES.md)**.

## CLI alternative

With collections installed and AAP reachable:

```bash
export AAP_HOSTNAME=https://aap.example.com
export AAP_USERNAME=admin
export AAP_PASSWORD='...'
# or: export AAP_TOKEN='...'

ansible-galaxy collection install -r aap-playground-setup/collections/requirements.yml
ansible-playbook aap-playground-setup/playbook.yml
```

Optional credential / EE overrides (**initial create only** — credentials use
`state: exists`; see [`extra_vars.example.yml`](extra_vars.example.yml)):

| Extra var | Used for |
|-----------|----------|
| `playground_demos` | List of catalog demo names (`[]` / omit = Setup JT only) |
| `playground_apply_all_demos` | `true` → apply every demo (CLI convenience) |
| `playground_machine_username` | Machine credential username |
| `playground_satellite_url` | Satellite credential host |
| `playground_satellite_username` | Satellite credential username |
| `playground_satellite_password` | Satellite credential password |
| `playground_vmware_username` | VMware vSphere credential username |
| `playground_vmware_password` | VMware vSphere credential password |
| `playground_offline_token` | Hub / offline-token credential |
| `playground_ee_registry` | Registry prefix for Kerberos / WinRM EE images |
| `playground_ee_builder_registry_credentials` | EE Builder Secrets: registry credentials **YAML text** (`host: {username: …, password: …}`) |
| `playground_ee_builder_hub_token` | EE Builder Secrets: Private Automation Hub token |
| `playground_ee_builder_galaxy_tokens` | EE Builder Galaxy Tokens: **YAML text** (`rh_console: …`) |
| `playground_ee_builder_ocp_token` / `playground_ee_builder_ocp_ca_cert` | EE Builder OpenShift container group credential (see [openshift/README.md](openshift/README.md)) |
| `playground_ee_builder_instance_group_enabled` | `false` on VM-based AAP: no container group, the EE Builder JT uses the default instance group |

```bash
cp aap-playground-setup/extra_vars.example.yml /tmp/playground-cac-extra.yml
# edit /tmp/playground-cac-extra.yml — do not commit secrets
ansible-playbook aap-playground-setup/playbook.yml -e @/tmp/playground-cac-extra.yml
```

First-time UI setup is two launches: **6a** (no survey yet) refreshes the Setup
JT and shared objects without demos; **6b** uses the new multiselect to pick
demos (default all). See [CLICKOPS_GUIDE.md](docs/CLICKOPS_GUIDE.md). Credential
shells use `state: exists` so later runs do not overwrite UI edits.

## What gets created

| Object | Notes |
|--------|-------|
| Organization | `Lenny's Ansible Playground` (always) |
| Projects | This git repo (always); [ansible-ee-playground](https://github.com/lennysh/ansible-ee-playground) only with **EE Builder** |
| Inventories | Localhost always; fake-hosts / Windows / EE Builder only if selected demos need them |
| Groups | `ee_builders` (EE Builder inventory) only with **EE Builder** |
| Credentials | AAP always; Machine / Satellite / Offline Token / VMware / EE Builder Secrets / EE Builder Galaxy Tokens only if selected demos need them (`state: exists`) |
| Credential type | Custom types only when a kept credential uses them |
| Execution environments | Kerberos / WinRM / ee-builder images only if those demos are selected |
| Instance groups | *Playground EE Builder (OpenShift)* container group only with **EE Builder** (and `playground_ee_builder_instance_group_enabled`) |
| Job templates | Setup JT always + selected `Demo \| …` surveys |

Selection filtering: `playbook.yml` derives supporting objects from each
selected JT (plus `playground_always_*` / optional `playground_demo_deps` in
[`vars/bootstrap.yml`](vars/bootstrap.yml)).

Dynamic-inventory demos, `demos/lint-noqa`, and unfinished stubs are not given
job templates.

## EE Builder demo

**`Demo | EE Builder | Build EE`** builds (and pushes) one Execution
Environment from [ansible-ee-playground](https://github.com/lennysh/ansible-ee-playground)
**inside** the `ee-builder-rhel9` EE: no builder VM, and no AAP *Container
Run Options* changes on VM-based execution nodes.

**AAP on OpenShift:** default job pods can't run podman. The job runs in the
*Playground EE Builder (OpenShift)* container group instead: user-namespace
pods in a shared `aap-ee-builder` namespace that all AAP installs on the
cluster can use. One-time cluster setup and the credential values:
**[openshift/README.md](openshift/README.md)**. On VM-based AAP, set
`playground_ee_builder_instance_group_enabled: false`. The playbook
(`build_ee.yml`) and EE definitions live in that repo. See its
`docs/ee-builder-ee.md`.

Before the first launch:

1. **Build and push the builder EE** from ansible-ee-playground
   (`build_ee.yml -e ee_file=ee_definitions/ansible-automation-platform-27/ee-builder-rhel9_v1.0.0.yml`)
   to `playground_ee_builder_image` (`vars/bootstrap.yml`). If that
   repository is private, add a registry credential to the
   `ee-builder-rhel9` EE in AAP.
2. **ansible-ee-playground settings**: in its `config/settings.yml`, set the
   `hub:` host of the `pah` entry in `ee_galaxy_servers` (and push the change),
   because AAP syncs the repo from GitHub.
3. **OpenShift only:** apply the namespace manifest and fill in the
   *Playground EE Builder OpenShift* credential (token + CA), see
   [openshift/README.md](openshift/README.md).
4. **Fill in the credentials** (created empty, `state: exists`):
   * *Playground EE Builder Secrets*: registry credentials YAML (one entry
     per registry host the EEs pull base images from or push to, e.g.
     `registry.redhat.io`, `quay.io`, your PAH) + PAH token.
   * *Playground EE Builder Galaxy Tokens*: tokens for the other galaxy
     servers, e.g. `rh_console: <console.redhat.com offline token>`.
     Optional: servers without a token are used anonymously.

The survey's EE file list is `playground_ee_builder_definitions` in
[`vars/bootstrap.yml`](vars/bootstrap.yml). Update it when files are added
in ansible-ee-playground, then re-run **Playground | Apply CaC**.
