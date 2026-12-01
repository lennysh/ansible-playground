# OpenShift: shared namespace for EE Builder jobs

`Demo | EE Builder | Build EE` runs podman **inside** the job to build
Execution Environments. AAP's default job pods on OpenShift can't do that:
podman fails with `cannot clone: Operation not permitted`, because rootless
podman must create a user namespace and the default pod security blocks it.

The fix (OpenShift **4.20+**) is to run these job pods in their **own Linux
user namespace** (`hostUsers: false`) under the built-in **`nested-container`**
SCC. Inside, podman has 65,536 ids and the capabilities it needs, while
staying unprivileged on the node. These pods run in one **shared namespace**
that every AAP install on the cluster can use (one container group per AAP).

Reference: OpenShift 4.20 *Nodes → Working with pods → Running pods in Linux
user namespaces*.

## One-time cluster setup (cluster-admin)

```bash
oc apply -f aap-playground-setup/openshift/ee-builder-namespace.yml

# Narrow the namespace UID/GID range AFTER creation (see the manifest header
# for why it can't be in the Namespace object):
oc annotate ns aap-ee-builder --overwrite \
  openshift.io/sa.scc.uid-range=1000/10000 \
  openshift.io/sa.scc.supplemental-groups=1000/10000
```

This creates, in namespace `aap-ee-builder`:

| Object | Purpose |
| :-- | :-- |
| ServiceAccount `aap-ee-builder-sa` + Secret `aap-ee-builder-sa-token` | What each AAP authenticates with, and what the job pods run as |
| Role / RoleBinding `aap-ee-builder-role` | The permissions AAP needs for container groups (pods, logs, attach, secrets) |
| RoleBinding to `system:openshift:scc:nested-container` | Lets the pods use the `nested-container` SCC |
| ConfigMap `aap-ee-builder-storage-conf` | fuse-overlayfs `storage.conf` for podman in the pod (rootless podman ignores the image's `/etc` setting and a kernel overlay mount is denied) |

## Per AAP install

1. Run **Playground | Apply CaC** with the **EE Builder** demo selected. It
   creates the container group *Playground EE Builder (OpenShift)* (with the
   tested pod spec from `playground_ee_builder_pod_spec` in
   [`../vars/bootstrap.yml`](../vars/bootstrap.yml)) and points the job
   template at it.
2. Fill in the credential **Playground EE Builder OpenShift** in the AAP UI:

   | Field | Value |
   | :-- | :-- |
   | OpenShift or Kubernetes API Endpoint | `https://kubernetes.default.svc` (pre-filled; AAP runs on the same cluster) |
   | API authentication bearer token | `oc extract secret/aap-ee-builder-sa-token -n aap-ee-builder --keys=token --to=-` |
   | Certificate Authority data | `oc extract secret/aap-ee-builder-sa-token -n aap-ee-builder --keys=ca.crt --to=-` |
   | Verify SSL | checked |

The same token works for all AAP installs.

## What the pod spec does

| Setting | Why |
| :-- | :-- |
| `hostUsers: false` + annotation `openshift.io/required-scc: nested-container` | Own user namespace, so podman can create its nested namespaces (`clone`, `newuidmap`) |
| `runAsUser: 1000`, `runAsGroup: 1000` | The EE's `podman` user. Its `/etc/subuid` range applies, and `newuidmap` requires the process group to match the user's primary group (group 0 fails) |
| `capabilities: [SETUID, SETGID]`, `procMount: Unmasked`, `allowPrivilegeEscalation: true` | `newuidmap`/`newgidmap` and the inner containers' `/proc` |
| `io.kubernetes.cri-o.Devices: /dev/fuse,/dev/net/tun` + `CONTAINERS_STORAGE_CONF` (ConfigMap) | fuse-overlayfs for podman's storage |
| `emptyDir` on `/runner` | AAP's private data dir. The image's `/runner` is only writable by group 0 |
| `emptyDir` on `/home/podman/.local/share/containers` | podman image and layer storage (removed with the pod) |

The `nested-container` SCC only allows `configMap`, `csi`, `downwardAPI`,
`emptyDir` and `ephemeral` volumes, so the pod mounts no secrets.

## Verified on this cluster (OpenShift 4.20.25)

In a pod with exactly this spec, in `aap-ee-builder`:

* admitted under the `nested-container` SCC, in its own user namespace
  (`0 → <host uid> ×65536`)
* podman pulls images and builds with `RUN` steps (fuse-overlayfs)
* the real `build_ee.yml` from ansible-ee-playground (inventory `localhost`)
  built an EE: `localhost/zz-smoke:0.0.1`, 0 failed tasks, image runs

Not yet verified: launching it from each AAP version (2.4 / 2.5 / 2.6 /
2.7). AAP passes the pod spec to OpenShift through receptor. If an older
version drops `hostUsers`, the pod is rejected by the `nested-container`
SCC (it requires a user namespace), which is easy to spot in the job output.

## Troubleshooting

| Symptom | Cause / fix |
| :-- | :-- |
| `cannot clone: Operation not permitted` | Job ran in a default pod: the job template isn't using the *Playground EE Builder (OpenShift)* instance group |
| `unable to find annotation openshift.io/sa.scc.mcs` | The UID range annotations were set when the namespace was created. Remove them, let OpenShift allocate, then re-annotate (see the manifest header) |
| `failed to mount overlay for metacopy check ... permission denied` | `/dev/fuse` annotation or `CONTAINERS_STORAGE_CONF` / ConfigMap missing from the pod |
| `newuidmap: Target process ... is owned by a different user ... gid:0 pw_gid:1000` | Pod runs with `runAsGroup: 0`. Use `1000` |
| Pod forbidden by SCC | Namespace UID range not `1000/10000`, or the SCC RoleBinding is missing |

Remove everything: `oc delete namespace aap-ee-builder`.
