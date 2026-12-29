# Code Flow: MR !103 — RHOSO 18.0 GitOps Adoption (Segments A / B / C)

## Overview

This document maps every YAML file in the MR to its corresponding step in
[gitops-adoption-segments-plan.md](gitops-adoption-segments-plan.md).
The adoption spans three ArgoCD Applications, each triggered manually.
Auto-sync is OFF on all three; `argocd app sync <name>` is the only trigger.

**Reference PDF:** `/home/pkomarov/Documents/docs/rhoso-migrate-18-0-pdf.pdf`

---

## Two-Layer Architecture with CI — How GitLab CI, Helm, ArgoCD, and Kustomize relate

```
╔══════════════════════════════════════════════════════════════════════════╗
║  CI ENTRY POINT — GitLab CI                                              ║
║  Repo: gitlab.cee.redhat.com/rhos-upgrades/rhos-upgrades-gitops          ║
║  File: .gitlab-ci.yml  (manually triggered — push to push never fires)   ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  Stage: validate                                                          ║
║    └─ validate:parameters   → echo CI vars, sanity check                 ║
║    └─ validate:non-regression → ./tests/validate-architecture.sh         ║
║                                                                          ║
║  Stage: hardware_setup  (child pipeline: gitlab/pipelines/ci-framework-  ║
║    └─ hardware_setup:9.4   vms.yaml)                                     ║
║       ci-framework reproducer → virsh VMs, OCP cluster, networking       ║
║       injects Red Hat CA into cluster-wide proxy bundle                  ║
║                                                                          ║
║  Stage: deploy_environment  (child pipeline: gitlab/pipelines/           ║
║    └─ deploy_environment:*   deployment.yaml, strategy: mirror)          ║
╚══════════════════════════════════════════════════════════════════════════╝
                                │
                                ▼  child pipeline triggers
╔══════════════════════════════════════════════════════════════════════════╗
║  CI CHILD PIPELINE — gitlab/pipelines/deployment.yaml                    ║
║  Runner: podman-runner on controller-0 (SSH via cifmw_reproducer_key)    ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  Stage: prepare_environment                                              ║
║    └─ deploy_vault_operator                                              ║
║         → ansible-playbook playbooks/deploy-vault.yaml                   ║
║    └─ bootstrap_gitops   ◄─── INSTALLS ARGOCD ON OCP CLUSTER            ║
║         → ansible-playbook playbooks/bootstrap-gitops.yaml               ║
║           • oc apply -k manifests/operations/gitops-bootstrap/subscribe  ║
║           • waits for openshift-gitops-operator Subscription             ║
║           • oc apply -k manifests/operations/gitops-bootstrap/enable     ║
║           • waits for ArgoCD CR phase == Available                       ║
║           • argocd login <route> --username admin                        ║
║    └─ deploy_operator_deps → ansible-playbook playbooks/deploy-operator- ║
║    └─ argocd_cluster_rbac    deps.yaml                                   ║
║         → oc apply -k manifests/cluster-rbac/                            ║
║                                                                          ║
║  Stage: openstack_operator                                               ║
║    └─ install_openstack_operator                                         ║
║         → ansible-playbook playbooks/deploy-argocd-app.yaml              ║
║           -e application_name=openstack-operators                        ║
║           -e kustomize_path=manifests/operators/openstack/overlays/...   ║
║           -e git_target_revision=${CI_COMMIT_SHA}  ◄── pins to MR commit ║
║           PLAYBOOK STEPS:                                                ║
║             1. jinja2 render applications/templates/basic-app.yaml.j2    ║
║             2. oc apply -f /tmp/argocd-apps/openstack-operators.yaml     ║
║             3. argocd app sync openstack-operators                       ║
║             4. argocd app wait openstack-operators --health              ║
║                                                                          ║
║  Stages: ctlplane_init / ctlplane_secrets / network_infrastructure /     ║
║          ctlplane / dataplane / post_deployment                          ║
║    └─ same pattern: deploy-argocd-app.yaml playbook per app              ║
║         oc apply + argocd app sync + argocd app wait (gate on Healthy)  ║
╚══════════════════════════════════════════════════════════════════════════╝
                                │
  ┌─────── Adoption-specific path ────────────────────────────────────────┐
  │                             │                                          │
  │  OPTIONAL: CI also deploys 17.1 on infra                              │
  │    → ci-framework_pkomarov/deploy-osp-adoption.yml                    │
  │      (OSP 17.1 undercloud + overcloud on virsh VMs)                   │
  └───────────────────────────────────────────────────────────────────────┘
                                │
                                ▼  VP GitOps loop activates Layer 1
╔══════════════════════════════════════════════════════════════════════════╗
║  LAYER 1 — HELM (VP Framework)                                           ║
║  Repo: gitlab.cee.redhat.com/rhos-gitops/internal_vp                     ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  overrides/values-rhoso-gitops.yaml                                      ║
║  ┌──────────────────────────────────────────────────────┐                ║
║  │  openstack-adopt-sega:                               │                ║
║  │    repoURL: rhos-gitops/examples.git                 │                ║
║  │    targetRevision: <MR !103 branch>  ◄── CI override │                ║
║  │    path: .../adoption/segment-a                      │                ║
║  │    syncPolicy: {}   ← auto-sync OFF                  │                ║
║  │  openstack-adopt-segb / openstack-adopt-segc         │                ║
║  │    (same pattern, pointing at segment-b / segment-c) │                ║
║  └──────────────────────────────────────────────────────┘                ║
║                       │                                                  ║
║                       │ helm template → rendered ArgoCD Application CRs  ║
╚═══════════════════════╪══════════════════════════════════════════════════╝
                         │
                         ▼ oc apply (VP GitOps loop / deploy-argocd-app.yaml)
╔══════════════════════════════════════════════════════════════════════════╗
║  OCP CLUSTER — ArgoCD (openshift-gitops namespace)                       ║
║                                                                          ║
║  Application CR: openstack-adopt-sega   (auto-sync OFF → OutOfSync)     ║
║  Application CR: openstack-adopt-segb   (auto-sync OFF → OutOfSync)     ║
║  Application CR: openstack-adopt-segc   (auto-sync OFF → OutOfSync)     ║
╚═══════════════════════╪══════════════════════════════════════════════════╝
                         │
                         │  CI or operator manually gates each segment:
                         │
                         │  [CI job or operator]
                         │  argocd app sync openstack-adopt-sega
                         │  argocd app wait openstack-adopt-sega --health
                         │        ↓ Healthy
                         │  [human: stop 17.1 services] ← MANUAL GATE
                         │  argocd app sync openstack-adopt-segb
                         │  argocd app wait openstack-adopt-segb --health
                         │        ↓ Healthy
                         │  [human: stop nova-compute] ← POINT OF NO RETURN
                         │  argocd app sync openstack-adopt-segc
                         │  argocd app wait openstack-adopt-segc --health
                         │
                         ▼ ArgoCD pulls git source at MR !103 commit
╔══════════════════════════════════════════════════════════════════════════╗
║  LAYER 2 — KUSTOMIZE (Adoption content)                                  ║
║  Repo: gitlab.cee.redhat.com/rhos-gitops/examples  (MR !103)             ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  environments/cifmw-demo/adoption/segment-b/                             ║
║  ┌────────────────────────────────────────────────┐                      ║
║  │  kustomization.yaml     ← ArgoCD entry-point   │                      ║
║  │    transformers: NamespaceTransformer(openstack)│                      ║
║  │    resources:                                  │                      ║
║  │      - phase2c-db-migrate-rbac.yaml (PreSync-2)│                      ║
║  │      - phase2c-db-migrate-job.yaml  (PreSync-1)│                      ║
║  │      - phase2c-ovn-copy-job.yaml   (PreSync  0)│                      ║
║  │      - phase3-controlplane.yaml    (Sync    w10)│                      ║
║  └────────────────────────────────────────────────┘                      ║
║                       │                                                  ║
║                       │ kustomize build (concatenate + namespace-stamp)  ║
╚═══════════════════════╪══════════════════════════════════════════════════╝
                         │
                         ▼ rendered manifest
╔══════════════════════════════════════════════════════════════════════════╗
║  OCP CLUSTER — openstack namespace (wave-ordered apply)                  ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  [PreSync w-2]  RBAC (SA db-migrate)                                     ║
║       ↓                                                                  ║
║  [PreSync w-1]  Job: db-migrate    → dumps 17.1 DBs into Galera          ║
║       ↓ exits 0                                                          ║
║  [PreSync  w0]  Job: ovn-copy      → creates PVCs, copies OVN DBs        ║
║       ↓ exits 0                                                          ║
║  [Sync    w10]  OpenStackControlPlane (full adopt)                       ║
║                 OVN DB clusters + all API services enabled               ║
║       ↓ Ready == True                                                    ║
║  argocd app wait --health → CI gate passes → next CI stage               ║
╚══════════════════════════════════════════════════════════════════════════╝
```

### How CI activates each layer

| CI step | Repo / file | What it does |
|---|---|---|
| `validate:non-regression` | `rhos-upgrades-gitops/.gitlab-ci.yml` | Lints kustomize overlays with `validate-architecture.sh` |
| `hardware_setup` | `gitlab/pipelines/ci-framework-vms.yaml` | Creates virsh VMs + OCP cluster via ci-framework reproducer |
| `bootstrap_gitops` | `playbooks/bootstrap-gitops.yaml` | Installs ArgoCD operator; logs in; sets up argocd CLI on runner |
| `install_openstack_operator` and each `deploy_*` stage | `playbooks/deploy-argocd-app.yaml` | Renders an Application CR from a Jinja2 template, `oc apply`s it, calls `argocd app sync` + `argocd app wait` |
| Adoption: deploy 17.1 | `ci-framework_pkomarov/deploy-osp-adoption.yml` | Deploys OSP 17.1 on the virsh VMs so there is a source environment to migrate from |
| Adoption: sync sega/b/c | Same `deploy-argocd-app.yaml` or manual `argocd app sync` | Gates each segment on `--health`; manual human steps between segments |

**Key CI constraint:** `git_target_revision=${CI_COMMIT_SHA}` pins every ArgoCD Application to the exact commit of the MR under test — ArgoCD pulls exactly the files from MR !103, not `main`.

### Repo roles at a glance

| Repo | Tool | Owns |
|---|---|---|
| `rhos-upgrades/rhos-upgrades-gitops` | GitLab CI | Orchestrates the whole pipeline; bootstraps ArgoCD |
| `rhos-gitops/internal_vp` | Helm | ArgoCD `Application` CRs (the control plane) |
| `rhos-gitops/examples` (MR !103) | Kustomize | Adoption content (Jobs, NodeSets, OSCP overlays) |
| `ci-framework_pkomarov` | Ansible | 17.1 source environment provisioning; infra teardown |
| OCP cluster | ArgoCD | Executes the sync, enforces wave order |

Helm never touches the adoption YAMLs. Kustomize never touches the Application CRs. CI bootstraps the whole stack and gates each segment on health before proceeding.

```
[Manual: Phase 0 prereqs]      → argocd app sync openstack-adopt-sega
        ↓  Synced+Healthy
[Manual: Phase 2b stop 17.1]   → argocd app sync openstack-adopt-segb
        ↓  Synced+Healthy
[Manual: Phase 4-pre ★ PONR]  → argocd app sync openstack-adopt-segc
        ↓  PostSync complete
[Commit cleanup → resync segb]   ← adoption fully done
```

Legend — 🟢 reconciled (ArgoCD owns and continuously re-applies) · 🟡 one-shot Job (fires once, exits)

---

## Segment A — `adoption-segA` (Phases 1 + 2a)

**Plan reference:** segments-plan.md §"Segment A — adoption-segA (Phases 1 + 2a)"

**Trigger:** human runs `argocd app sync openstack-adopt-sega` after Phase 0 prereqs pass.
**Gate out:** human performs Phase 2b (stop 17.1 services) — then triggers Segment B.

### Kustomization entry-point

**File:** [segment-a/kustomization.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/kustomization.yaml)

Assembles all Segment A resources in ArgoCD wave order. NamespaceTransformer ensures every
resource lands in the `openstack` namespace even if the YAML omits it.

```
Resources (in kustomization order):
  phase1-cert-import-rbac.yaml   → PreSync RBAC (wave -2)
  phase1-cert-import-job.yaml    → PreSync Job  (wave -1)
  phase1-issuer.yaml             → Sync wave 15
  phase2a-controlplane.yaml      → Sync wave 20
```

**Plan mapping:** "New files — segment-a/ kustomization.yaml"

---

### Step A-1 · cert-import RBAC

**File:** [segment-a/phase1-cert-import-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase1-cert-import-rbac.yaml)
**Wave:** PreSync -2 (runs before the PreSync Job)
**Bucket:** 🟡 (RBAC is applied once, not reconciled post-PreSync)

**Purpose:** Creates the `cert-import` ServiceAccount, Role (get/create/patch/apply Secrets), and RoleBinding so the cert-import Job has the OCP permissions it needs to write the three adoption Secrets.

**Plan mapping:** "cert-import Job (PreSync hook) does: … Write directly to 3 OCP Secrets via `oc apply`"

---

### Step A-2 · cert-import Job (Phase 1 — TLS-e cert migration)

**File:** [segment-a/phase1-cert-import-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase1-cert-import-job.yaml)
**Wave:** `argocd.argoproj.io/hook: PreSync` / `sync-wave: "-1"`
**Bucket:** 🟡 one-shot

**Purpose:** SSHes to the 17.1 undercloud (which is still running during Segment A) and migrates
all TLS material needed for RHOSO cert-manager and Keystone, writing directly into OCP Secrets.

**Execution:**
1. Fetches CA cert from `/etc/ipa/ca.crt` via SSH.
2. Exports CA private key with `pki-server cert-export caSigningCert` → `openssl pkcs12` (FreeIPA NSSDB).
3. Reads Keystone fernet keys from `puppet-generated/keystone/etc/keystone/fernet-keys/{0,1}`.
4. Reads Keystone credential keys from `puppet-generated/keystone/etc/keystone/credential-keys/{0,1}`.
5. Writes three OCP Secrets via `oc apply --server-side --force-conflicts`:
   - `rootca-internal` (`kubernetes.io/tls`) — cert-manager CA Issuer
   - `combined-ca-bundle` (`Opaque`) — RHOSO service trust bundle
   - `keystone` (`Opaque`) — `FernetKeys0/1` + `CredentialKeys0/1`
6. Exits 0 on success; fails loud on any missing cert or unreachable host.

**Env / Secrets consumed:**
- `adopt-params` ConfigMap: `UNDERCLOUD_HOST`, `UNDERCLOUD_USER`
- `undercloud-ssh-key` Secret: key `id_rsa` (SSH private key, created by `adoption-prereq` CI job)

**Plan mapping:** "cert-import Job (PreSync hook) does" (plan §Phase 1, points 1–5)

---

### Step A-3 · Issuer rootca-internal (Phase 1 — wave 15)

**File:** [segment-a/phase1-issuer.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase1-issuer.yaml)
**Wave:** 15
**Bucket:** 🟢 reconciled

**Purpose:** Tells cert-manager to use the 17.1 FreeIPA CA (now in `rootca-internal` Secret
written at PreSync) as the signing CA for all RHOSO service certificates.

**Key detail:** All four issuer labels must be present for the openstack-operator to discover
this Issuer for the matching service endpoint types:
```yaml
labels:
  osp-rootca-issuer-public: ""
  osp-rootca-issuer-internal: ""
  osp-rootca-issuer-libvirt: ""
  osp-rootca-issuer-ovn: ""
```

**Ordering:** cert-import (PreSync) writes `rootca-internal` Secret → Issuer (wave 15) references
it → OSCP (wave 20) issues Certificate CRs pointing at this Issuer.

**Plan mapping:** "Issuer `rootca-internal` — tells cert-manager to use `rootca-internal` Secret as signing CA … Labels required: osp-rootca-issuer-public, osp-rootca-issuer-internal, osp-rootca-issuer-libvirt, osp-rootca-issuer-ovn"

---

### Step A-4 · OpenStackControlPlane back-end overlay (Phase 2a — wave 20)

**File:** [segment-a/phase2a-controlplane.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase2a-controlplane.yaml)
**Wave:** 20
**Bucket:** 🟢 reconciled — ArgoCD health-checks backend service conditions (see note)

> **Expected Seg A end-state:** ArgoCD shows `Health: Progressing`, not Healthy. This is expected
> and not a fault. The openstackclient needs `openstack-config` (created by Keystone at Seg B);
> with Keystone disabled, `ClientReady: Unknown` and `Ready: Unknown` persist until Seg B.
> **Confirm Seg A complete by checking backend conditions, not `Ready` or ArgoCD health:**
> `OpenStackControlPlaneDNSReadyCondition`, `OpenStackControlPlaneMariaDBReady`,
> `OpenStackControlPlaneMemcachedReady`, `OpenStackControlPlaneRabbitMQReady` — all must be `True`.
> See E.2.7 in the execution plan for the full check command.
>
> **Condition name quirk:** Galera reports as `OpenStackControlPlaneMariaDBReady` (operator kept
> the old name despite the `mariadb` → `galera` CRD rename in openstack-operator v1.24.0).

**Purpose:** Deploys the RHOSO 18 control-plane **infrastructure only** while OSP 17.1 is still
running. All OpenStack API services are `enabled: false`. No data migration at this stage.

**What is enabled:**
| Service | Why |
|---|---|
| `dns` | Required early alongside other back-ends (adoption guide p.87) |
| `memcached` | Session caching — must exist before API services |
| `galera.openstack` | Default cell Galera cluster — empty until Segment B |
| `galera.openstack-cell1` | Cell1 Galera cluster |
| `rabbitmq` | Default + cell1 message brokers |
| `tls` (podLevel + ingress) | References `rootca-internal` Issuer from wave 15 |

**What is disabled:**
- `ovn.enabled: false` — OVN starts in Segment B Phase 2c after `ovn-copy` populates PVCs
- All API services (`keystone`, `nova`, `neutron`, `glance`, `cinder`, `heat`, `swift`, `designate`, `barbican`, `octavia`, `ironic`, `manila`, `horizon`) — all `enabled: false`

**Key annotation:** `argocd.argoproj.io/sync-options: Prune=false` — prevents ArgoCD from deleting
the OSCP CR when the operator adds defaulted fields (which makes it appear OutOfSync).

**Plan mapping:** "Phase 2a — Back-end services: OpenStackControlPlane CR (back-end overlay) has … all OpenStack API services disabled … OVN disabled"

---

## Segment B — `adoption-segB` (Phases 2c + 3)

**Plan reference:** segments-plan.md §"Segment B — adoption-segB (Phases 2c + 3)"

**Trigger:** human runs `argocd app sync openstack-adopt-segb` after Phase 2b (17.1 services stopped — downtime window open).
**Gate out:** human performs Phase 4-pre (stop 17.1 compute — ★ POINT OF NO RETURN) — then triggers Segment C.

### Kustomization entry-point

**File:** [segment-b/kustomization.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/kustomization.yaml)

```
Resources (in kustomization order):
  phase2c-db-migrate-rbac.yaml   → PreSync RBAC (wave -2)
  phase2c-db-migrate-job.yaml    → PreSync Job  (wave -1) ~10 min
  phase2c-ovn-copy-job.yaml      → PreSync Job  (wave  0) ~5 min
  phase3-controlplane.yaml       → Sync wave 10           ~21 min
```

**Downtime window opens when this sync is triggered and closes when OSCP is Ready (~33 min total).**

---

### Step B-1 · db-migrate RBAC

**File:** [segment-b/phase2c-db-migrate-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase2c-db-migrate-rbac.yaml)
**Wave:** PreSync -2
**Bucket:** 🟡

**Purpose:** Creates the `db-migrate` ServiceAccount with permissions to exec into Galera Pods,
get/create/patch PVCs, and create/delete Pods. Used by both db-migrate and ovn-copy Jobs.

**Plan mapping:** "Source cloud SSH credentials: RESOLVED … `undercloud-ssh-key` Secret … `adopt-params` ConfigMap"

---

### Step B-2 · db-migrate Job (Phase 2c — DB migration)

**File:** [segment-b/phase2c-db-migrate-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase2c-db-migrate-job.yaml)
**Wave:** `argocd.argoproj.io/hook: PreSync` / `sync-wave: "-1"`
**Bucket:** 🟡 one-shot (~10 min)

**Purpose:** Dumps all 17.1 service databases from the Galera VIP and restores them into the
RHOSO MariaDB clusters, with renaming and multi-galera routing for cell1 DBs.

**Execution:**
1. Connects to 17.1 Galera VIP (`SOURCE_MARIADB_IP`) directly (Pod is on `internalapi-static` NAD).
2. For each database in the rename map:
   - `ovs_neutron` → `neutron` (Galera `openstack`)
   - `nova` → `nova_cell1` (Galera `openstack-cell1`)
   - `nova_api`, `nova_cell0`, `keystone`, `glance`, `cinder`, `heat`, `designate` → same name (Galera `openstack`)
3. Runs `CREATE DATABASE IF NOT EXISTS … CHARACTER SET utf8 COLLATE utf8_general_ci`.
4. Pipes `mysqldump | mysql` for each DB into the correct RHOSO Galera instance.
5. Nova cell cleanup: `DELETE FROM nova_cell*/services WHERE binary != 'nova-compute'`.
6. `UPDATE nova_api.cell_mappings SET name='cell1' WHERE name='default'`.
7. Exits 0 only if all DBs restore successfully.

**Key design decision — multi-galera routing:**
- Cell1 DBs (`nova_cell1`) → `openstack-cell1-galera-0`
- All other DBs → `openstack-galera-0`

This matches the two Galera clusters deployed in Segment A Phase 2a.

**Plan mapping:** "db-migrate Job does: … mysqldump from SOURCE_MARIADB_IP … restore into RHOSO MariaDB … run per-DB schema sync commands"

---

### Step B-3 · ovn-copy Job (Phase 2c — OVN DB migration)

**File:** [segment-b/phase2c-ovn-copy-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase2c-ovn-copy-job.yaml)
**Wave:** `argocd.argoproj.io/hook: PreSync` / `sync-wave: "0"` (runs after db-migrate)
**Bucket:** 🟡 one-shot (~5 min)

**Purpose:** Converts the 17.1 OVN Raft-cluster DB files to standalone format, creates the OVN
PVCs with the exact names the RHOSO StatefulSet expects, and copies the DB files into those PVCs.

**Execution:**
1. SSH to 17.1 controller-0 via undercloud jump host.
2. `ovsdb-tool cluster-to-standalone /tmp/ovnnb_db.db /var/lib/openvswitch/ovn/ovnnb_db.db`
3. `ovsdb-tool cluster-to-standalone /tmp/ovnsb_db.db /var/lib/openvswitch/ovn/ovnsb_db.db`
   (Note: `ovsdb-client backup tcp:...` is NOT used — 17.1 services are stopped so the port is unreachable.)
4. `scp` both `.db` files to the Job Pod.
5. Creates OVN PVCs via `oc apply` (10Gi each, `lvms-vg1`):
   - `ovndbcluster-nb-etc-ovn-ovsdbserver-nb-0`
   - `ovndbcluster-sb-etc-ovn-ovsdbserver-sb-0`
   (Names must match the OVNDBCluster StatefulSet `volumeClaimTemplate` exactly — adoption guide p.129.)
6. Creates helper Pod `ovn-copy-data` with both PVCs mounted.
7. `oc cp /tmp/ovnnb_db.db ovn-copy-data:/mnt/nb/ovnnb_db.db`
8. `oc cp /tmp/ovnsb_db.db ovn-copy-data:/mnt/sb/ovnsb_db.db`
   (Filename: `ovnnb_db.db` with underscore — OVN pod expects this exact name.)
9. Deletes helper Pod; exits 0 on success.

**Plan mapping:** "ovn-copy Job does (guide p.127-131 — uses `ovsdb-tool`, NOT `ovn-nbctl`): … ovsdb-tool cluster-to-standalone … Create OVN PVCs … Create helper pod … oc cp"

---

### Step B-4 · OpenStackControlPlane full adoption overlay (Phase 3 — wave 10)

**File:** [segment-b/phase3-controlplane.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase3-controlplane.yaml)
**Wave:** 10
**Bucket:** 🟢 reconciled — ArgoCD health-checks `Ready == True` (~21 min)

**Purpose:** Applies the full OSCP overlay that enables all RHOSO 18 OpenStack API services and
OVN, in the adoption order required by the guide. This is the control-plane adoption — all 17.1
API endpoints are taken over by RHOSO here.

**What changes from Segment A:**
| Addition | Detail |
|---|---|
| `ovn.enabled: true` | OVN DB clusters start and auto-load migrated data from the PVCs |
| `ovnDBCluster.ovndbcluster-nb/sb` | NB + SB clusters (1 replica lab / 3 HA prod) |
| `ovnNorthd.replicas: 1` | Northd enabled in same CR |
| All API services enabled | Adoption order: keystone → barbican → neutron → glance → cinder → placement → nova → heat → swift → octavia → designate → manila → horizon |
| `ceph.enabled: false` | Placeholder; set true for Ceph deployments |

**Key annotation:** `argocd.argoproj.io/sync-options: Prune=false` — Segment B owns the OSCP
throughout; Segment A's OSCP is superseded but not deleted.

**Plan mapping:** "Phase 3 — Control-plane adoption: OpenStackControlPlane CR (full adopt overlay) enables services in order … Enable all services in adoption order … `ovn.enabled: true` with OVN DB clusters"

---

## Segment C — `adoption-segC` (Phases 4 + 5)

**Plan reference:** segments-plan.md §"Segment C — adoption-segC (Phases 4 + 5)"

**Trigger:** human runs `argocd app sync openstack-adopt-segc` after Phase 4-pre (nova-compute stopped on 17.1 compute nodes). **No rollback from this point.**
**Gate out:** `adoption-validate` PostSync Job exits 0 — adoption complete.

### Kustomization entry-point

**File:** [segment-c/kustomization.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/kustomization.yaml)

```
Resources (in wave order):
  phase4-nncp-derive-rbac.yaml         → wave -6   NNCP derive SA/Role/ClusterRole
  phase4-postsync-rbac.yaml            → wave 10   adoption-jobs SA/Role for PostSync Jobs
  phase4-nncp-derive-job.yaml          → PreSync -5 derive NNCPs from 17.1 computes; write nncp-derived-config
  phase4-nncp.yaml                     → wave 10   static NNCP fallback example
  phase4-nova-cells-config.yaml        → wave 10   nova-cells-global-config ConfigMap
  phase4-nodeset-compute.yaml          → wave 15   OpenStackDataPlaneNodeSet (compute)
  phase4-deployment-prevalidate.yaml   → wave 16   DataPlaneDeployment (pre-adoption-validation)
  phase4-nodeset-patch-job.yaml        → wave 17   Sync hook: patch NodeSet fixedIPs + bridge name
  phase4-deployment-cleanup.yaml       → wave 18   DataPlaneDeployment (tripleo-cleanup)
  phase4-deployment-adopt.yaml         → wave 20   DataPlaneDeployment (adoption ansible)
  phase4-deployment-ffu.yaml           → wave 30   DataPlaneDeployment (FFU nova-only)
  phase4-nodeset-networker.yaml        → wave 35   OpenStackDataPlaneNodeSet (networker)
  phase4-deployment-networker.yaml     → wave 40   DataPlaneDeployment (networker ansible)
  phase5-postsync-ffu.yaml             → PostSync 0 patch OSCP + nova-manage db online_data_migrations
  phase5-postsync-jobs.yaml            → PostSync Jobs (waves 1/2/3)
```

---

### Step C-0a · NNCP derive RBAC (Phase 4 — wave -6)

**File:** [segment-c/phase4-nncp-derive-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nncp-derive-rbac.yaml)
**Wave:** -6 (applied before all other Sync-phase resources and before PreSync Jobs)
**Bucket:** 🟡

**Purpose:** Creates the `nncp-derive` ServiceAccount, Role, ClusterRole, RoleBinding, and ClusterRoleBinding. The same SA is used by both the PreSync derive job (wave -5) and the Sync hook patch job (wave 17).

**Permissions:**
- Role (namespace): get `undercloud-ssh-key`, get `adopt-params`, get/create/update/patch `nncp-derived-config`, get/patch `openstackdataplanenodesets`
- ClusterRole: get/create/update/patch/apply `nodenetworkconfigurationpolicies`

---

### Step C-0b · nncp-derive Job (Phase 4 — PreSync wave -5)

**File:** [segment-c/phase4-nncp-derive-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nncp-derive-job.yaml)
**Wave:** `argocd.argoproj.io/hook: PreSync` / `sync-wave: "-5"`
**Bucket:** 🟡 one-shot

**Purpose:** Derives per-node network configuration from the live 17.1 compute nodes at sync time. Avoids manual NNCP/fixedIP authoring by reading the actual 17.1 configuration.

**Execution:**
1. Reads `compute_node_ips` from `adopt-params` ConfigMap (space-separated ctlplane IPs).
2. For each compute node: SSHes via undercloud ProxyJump to `tripleo-admin@<ctlplane-ip>`.
3. Reads `/etc/os-net-config/tripleo_config.yaml` — parses bond members, VLAN IDs, IPs.
4. Reads `ovs-vsctl list Open .` — extracts `ovn-bridge-mappings` (e.g. `datacentre:br-ex`).
5. Applies a `NodeNetworkConfigurationPolicy` CR for each node via `oc apply`.
6. Writes `nncp-derived-config` ConfigMap with JSON: `{"edpm-compute-0": {"internalapi_ip": "...", "storage_ip": "...", "tenant_ip": "...", "bridge_mappings": "datacentre:br-ex"}}`.
7. This ConfigMap is consumed by the wave-17 `nodeset-patch` Sync hook job.

**Key design:** Two-stage because a PreSync job cannot patch a NodeSet that doesn't exist yet (ArgoCD creates it at wave 15). PreSync writes the ConfigMap; wave 17 reads it and patches the now-existing NodeSet.

**Plan mapping:** "nncp-derive PreSync Job … reads /etc/os-net-config/tripleo_config.yaml + ovs-vsctl list Open . … writes nncp-derived-config ConfigMap"

---

### Step C-1a · NNCP — NodeNetworkConfigurationPolicy (Phase 4 — wave 10)

**File:** [segment-c/phase4-nncp.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nncp.yaml)
**Wave:** 10
**Bucket:** 🟢 reconciled — ArgoCD health-checks `Available == True`

**Purpose:** Static fallback NNCP example for the cifmw-demo environment. In practice the `nncp-derive` PreSync job (wave -5) applies per-node NNCPs derived from the live 17.1 configuration before this static resource is applied. This file documents the expected network layout and serves as a manual override when the derive job is skipped.

**Key network layout (cifmw-demo):**
- `bond0` (active-backup): `enp6s0` + `enp7s0`
- `bond0.20` internalapi — `172.17.0.100/24`
- `bond0.21` storage — `172.18.0.100/24`
- `bond0.22` tenant (OVN Geneve tunnels) — no IP

**Plan mapping:** "wave 10 · NodeNetworkConfigurationPolicy · per-node NNCPs · 🟢 · NNCP Available == True"

---

### Step C-1b · nova-cells-global-config ConfigMap (Phase 4 — wave 10)

**File:** [segment-c/phase4-nova-cells-config.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nova-cells-config.yaml)
**Wave:** 10 (same wave as NNCP)
**Bucket:** 🟢 reconciled

**Purpose:** Provides the `nova-cells-global-config` ConfigMap with the FFU workaround flag that
allows nova-compute to register even though the control-plane nova is a newer version.

```yaml
data:
  04-disable-compute-check.conf: |
    [workarounds]
    disable_compute_service_check_for_ffu = True
```

This ConfigMap is referenced by the `nova-cell1` OpenStackDataPlaneService (`spec.dataSources.configMapRef`),
which injects it into the nova-compute configuration before the FFU DataPlaneDeployment runs.

**Plan mapping:** "nova-cells-global-config ConfigMap (sets `disable_compute_service_check_for_ffu=true`)"

---

### Step C-2 · OpenStackDataPlaneNodeSet — compute (Phase 4 — wave 15)

**File:** [segment-c/phase4-nodeset-compute.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nodeset-compute.yaml)
**Wave:** 15
**Bucket:** 🟢 reconciled — ArgoCD health-checks **`SetupReady == True`** (NOT `Ready`)

**Purpose:** Declares the adopted compute nodes as EDPM-managed. `preProvisioned: true` tells
the EDPM operator the nodes already exist — no provisioning from scratch. No Ansible runs at
wave 15; the operator sets `SetupReady: True` after validating the declaration.

**Why `SetupReady` not `Ready`:**
Using `Ready` would deadlock: wave 15 NodeSet `Ready` requires Ansible to complete, but Ansible
runs in the wave 20 Deployment — which cannot start until wave 15 is Healthy. `SetupReady` signals
only that the NodeSet declaration is valid, unblocking wave 20.

**Key fields:**
```yaml
spec:
  preProvisioned: true
  nodeTemplate:
    ansible:
      ansibleUser: tripleo-admin           # correct 17.1 compute SSH user
      ansibleSSHPrivateKeySecret: dataplane-adoption-secret
  services:
    - redhat
    - bootstrap
    - download-cache
    - configure-network
    - validate-network
    - install-os
    - configure-os
    - ssh-known-hosts
    - run-os
    - reboot-os
    - install-certs
    - ovn
    - neutron-metadata
    - libvirt
    - nova-cell1
    - telemetry
  ansibleVars:
    edpm_ovn_bridge_mappings: ["datacentre:br-ex"]
    edpm_ovn_bridge: br-int
    edpm_ovn_encap_type: geneve
    ovn_monitor_all: true
    edpm_ovn_remote_probe_interval: 60000
    edpm_ovn_ofctrl_wait_before_clear: 8000
    edpm_bootstrap_command: >
      sudo dnf -y upgrade openstack-selinux && sudo rm -f /run/virtlogd.pid
```

**Plan mapping:** "OpenStackDataPlaneNodeSet CR (adopted-compute) has: `preProvisioned: true` … `ansibleUser: tripleo-admin` … spec.services list (adoption variant)"

---

### Step C-2a · DataPlaneDeployment — pre-adoption-validation (Phase 4 — wave 16)

**File:** [segment-c/phase4-deployment-prevalidate.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-prevalidate.yaml)
**Wave:** 16 (after NodeSet SetupReady, before the main adoption Deployment)
**Bucket:** 🟡 one-shot

**Purpose:** Runs `osp.edpm.pre_adoption_validation` Ansible across adopted compute nodes to verify the 17.1 environment is ready for adoption (SSH connectivity, service state, disk space). Catches blockers before the irreversible adopt-deployment starts.

```yaml
spec:
  nodeSets: [adopted-compute]
  servicesOverride: [pre-adoption-validation]
```

**Plan mapping:** "wave 16 · DataPlaneDeployment · pre-adoption-validation"

---

### Step C-2b · nodeset-patch Job (Phase 4 — Sync hook wave 17)

**File:** [segment-c/phase4-nodeset-patch-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nodeset-patch-job.yaml)
**Wave:** `argocd.argoproj.io/hook: Sync` / `sync-wave: "17"`
**Bucket:** 🟡 one-shot

**Purpose:** Reads the `nncp-derived-config` ConfigMap written by the PreSync job and patches the `adopted-compute` NodeSet with fixedIPs and correct OVS bridge name. Runs after the NodeSet exists (wave 15) but before the main adoption Ansible (wave 20).

**Execution:**
1. Reads `nncp-derived-config` ConfigMap from the `openstack` namespace.
2. If absent or empty: exits 0 with a warning (graceful degradation — manual fixedIPs must be set in the base NodeSet YAML).
3. Builds a merge patch with `fixedIP` for internalapi/storage/tenant per node.
4. Sets `edpm_ovn_bridge_mappings` to the value read from `ovs-vsctl` on each compute (e.g. `datacentre:br-ex`).
5. Applies via `oc patch openstackdataplanenodeset adopted-compute --type=merge`.

**Key detail — why fixedIP matters:** OVN Geneve tunnel endpoints are set when EDPM configures the compute network. If IPAM re-allocates a different IP, the tunnel breaks. fixedIP ensures the same 17.1 internalapi/storage/tenant IPs are preserved across EDPM configuration.

**Plan mapping:** "nodeset-patch Sync hook Job … patches NodeSet: fixedIPs + correct OVS bridge name"

---

### Step C-2c · DataPlaneDeployment — tripleo-cleanup (Phase 4 — wave 18)

**File:** [segment-c/phase4-deployment-cleanup.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-cleanup.yaml)
**Wave:** 18 (after nodeset-patch, before the main adoption Deployment)
**Bucket:** 🟡 one-shot

**Purpose:** Runs `osp.edpm.tripleo_cleanup` Ansible to remove TripleO-managed configuration artifacts from compute nodes before EDPM takes over. Prevents conflicts between residual TripleO configs and the new EDPM config.

```yaml
spec:
  nodeSets: [adopted-compute]
  servicesOverride: [tripleo-cleanup]
```

**Plan mapping:** "wave 18 · DataPlaneDeployment · tripleo-cleanup"

---

### Step C-3 · DataPlaneDeployment — adopt (Phase 4 — wave 20)

**File:** [segment-c/phase4-deployment-adopt.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-adopt.yaml)
**Wave:** 20
**Bucket:** 🟡 one-shot — ArgoCD health-checks `Ready == True` (~15-40 min)

**Purpose:** Triggers the full adoption Ansible run across all compute nodes. Runs all 16
services in the NodeSet's services list (no `servicesOverride`). This is the main adoption
Deployment that configures OVN, neutron-metadata, libvirt, nova-cell1, and all EDPM services.

**Key point — no `servicesOverride`:** The adoption Deployment runs the full service list.
This distinguishes it from the FFU Deployment at wave 30 (nova-cell1 only) and the networker
Deployment at wave 40 (network+OVN services only).

**Plan mapping:** "DataPlaneDeployment CR (adopt-deployment) triggers Ansible runs across all adopted compute nodes. Health check gates on Ready == True."

---

### Step C-4 · DataPlaneDeployment — FFU (Phase 4 — wave 30)

**File:** [segment-c/phase4-deployment-ffu.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-ffu.yaml)
**Wave:** 30 (runs after wave 20 Deployment is Ready)
**Bucket:** 🟡 one-shot — ArgoCD health-checks `Ready == True` (~10 min)

**Purpose:** Fast-Forward Upgrade of nova-compute only. Runs `osp.edpm.nova` Ansible playbook
(via `nova-cell1` OpenStackDataPlaneService) with the FFU flag already set in the nova config.

```yaml
spec:
  servicesOverride:
    - nova-cell1
```

**What FFU touches on compute nodes:** Only nova-compute (package update + config + restart).
No other services (OVN, neutron-metadata, libvirt, telemetry) are affected.
Compute nodes remain on **RHEL 8.4** — OS upgrade to RHEL 9 is a separate post-adoption step.

**Plan mapping:** "FFU DataPlaneDeployment uses `servicesOverride: [nova-cell1]` to run only the nova FFU Ansible … wave 30 · DataPlaneDeployment · ffu-deployment · 🟡 · Deployment Ready == True"

---

### Step C-5 · OpenStackDataPlaneNodeSet — networker (Phase 4 — wave 35)

**File:** [segment-c/phase4-nodeset-networker.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nodeset-networker.yaml)
**Wave:** 35
**Bucket:** 🟢 reconciled — ArgoCD health-checks `SetupReady == True`

**Purpose:** Declares the 17.1 Controller/Networker nodes as EDPM-managed for OVN gateway
chassis role. These are pre-provisioned nodes; no OS-level provisioning.

**Services list (shorter than compute — no libvirt or nova):**
```
redhat, bootstrap, download-cache, configure-network, validate-network,
install-os, configure-os, ssh-known-hosts, run-os, install-certs,
ovn, neutron-metadata
```

**Critical differentiator:**
```yaml
ansibleVars:
  edpm_enable_chassis_gw: true   # marks this NodeSet as OVN gateway chassis
```
Without this flag, the networker node is not registered as an OVN GW chassis and no
north-south traffic routes through RHOSO.

**Plan mapping:** "Networker NodeSet services (no libvirt/nova — Networker nodes only): redhat, bootstrap, … ovn, neutron-metadata · Key var: `edpm_enable_chassis_gw: true`"

---

### Step C-6 · DataPlaneDeployment — networker (Phase 4 — wave 40)

**File:** [segment-c/phase4-deployment-networker.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-networker.yaml)
**Wave:** 40
**Bucket:** 🟡 one-shot — ArgoCD health-checks `Ready == True` (~5 min)

**Purpose:** Runs Ansible on the networker NodeSet, restricted to network and OVN services only.
`servicesOverride` skips OS-level services (install-os, configure-os, run-os, etc.) because the
networker node is pre-provisioned and already running RHEL.

```yaml
spec:
  nodeSets:
    - openstack-networker
  servicesOverride:
    - configure-network
    - validate-network
    - ovn
    - neutron-metadata
```

**Plan mapping:** "wave 40 · DataPlaneDeployment · networker-deployment · 🟡 · Deployment Ready == True"

---

### Step C-7a · PostSync wave 0 · ffu-post-steps

**File:** [segment-c/phase5-postsync-ffu.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase5-postsync-ffu.yaml)
**Bucket:** 🟡 — `backoffLimit: 3`

**Purpose:** Two-phase cleanup after the FFU DataPlaneDeployment (wave 30) and networker Deployment (wave 40) complete. Must run before `nova-discover-hosts` because `db online_data_migrations` must precede host discovery.

**Step 1 — OSCP patch (remove FFU workaround):**
Patches `disable_compute_service_check_for_ffu=false` on all five nova OSCP templates:
- `nova.template.apiServiceTemplate`
- `nova.template.metadataServiceTemplate`
- `nova.template.schedulerServiceTemplate`
- `nova.template.cellTemplates.cell0.conductorServiceTemplate`
- `nova.template.cellTemplates.cell1.conductorServiceTemplate`

Waits up to 10 minutes for OSCP `Ready == True` after the patch.

**Step 2 — nova-manage db online_data_migrations:**
Finds the nova-cell0-conductor and nova-cell1-conductor pods and runs:
```bash
nova-manage db online_data_migrations
```
on each. This is a required FFU post-step (adoption guide ch.5) before `discover_hosts`.

**Plan mapping:** "PostSync 0 · ffu-post-steps · patch OSCP (remove FFU workaround) + nova-manage db online_data_migrations (cell0+cell1)"

---

### Step C-7b · PostSync Jobs (Phase 5 — waves 1/2/3)

**File:** [segment-c/phase5-postsync-jobs.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase5-postsync-jobs.yaml)

All three Jobs run **after** every Sync-phase resource (including wave 40 networker Deployment)
is Synced+Healthy. Wave ordering within PostSync enforces sequencing; wave 0 (`ffu-post-steps`) completes first.

#### PostSync wave 1 · nova-discover-hosts

**Bucket:** 🟡 — `backoffLimit: 3`

**Purpose:** Runs `nova-manage cell_v2 discover_hosts --verbose` inside the nova-cell0-conductor
pod. Maps the newly adopted compute nodes into the Nova cells DB (FFU step 8 from the guide).
Runs after `ffu-post-steps` has completed `db online_data_migrations` (required ordering).

```bash
oc exec -n openstack <nova-cell0-conductor-pod> -- nova-manage cell_v2 discover_hosts --verbose
```

**Plan mapping:** "PostSync Jobs: `nova-discover-hosts`: `nova-manage cell_v2 discover_hosts --verbose` (step 8 of FFU)"

---

#### PostSync wave 2 · neutron-agent-cleanup

**Bucket:** 🟡 — `backoffLimit: 3`

**Purpose:** Deletes stale `ovn-controller-gateway` Neutron agent DB entries for old 17.1 controller nodes. OVN chassis re-registration is **automatic** when the EDPM `ovn` service starts on the networker nodes (wave 40) — no `ovn-nbctl lrp-gateway-chassis-add` intervention is needed. The stale Neutron records are what cause scheduler noise and must be cleaned up. Uses the pre-deployed openstackclient pod.

**Key distinction from prior approach:** The original design had an `ovn-gw-migrate` job using `ovn-nbctl` commands. This was incorrect — the OVN chassis IDs self-register when EDPM OVN starts. What the `data-plane-adoption` framework actually does is Neutron DB cleanup (`openstack network agent delete` for agents with `Alive: False`).

**Reference:** `data-plane-adoption/tests/roles/dataplane_adoption/tasks/neutron_agents_cleanup.yaml`

**Plan mapping:** "PostSync 2 · neutron-agent-cleanup · delete stale ovn-controller-gateway Neutron agents"

---

#### PostSync wave 3 · adoption-validate

**Bucket:** 🟡 — `backoffLimit: 1`

**Purpose:** End-to-end smoke test. Validates that the RHOSO control plane is operational after
the adoption. Uses the pre-deployed openstackclient pod (no pip install, no network dependencies). Failure surfaces issues for investigation — does NOT roll back the adoption.

**Checks performed (hard failures increment `FAILURES`; job exits 1 if `FAILURES > 0`):**
1. `openstack endpoint list --interface internal` — hard fail (service catalog must be populated; keystone must be reachable)
2. `openstack server list --all-projects` — soft warn (expected empty on fresh adoption without existing instances)
3. neutron-ovn-metadata-agent alive: `openstack network agent list --agent-type ovn-metadata-agent` — hard fail if not `Alive: True`
4. keystone internal ClusterIP HTTP probe: `curl http://<keystone-ClusterIP>:5000/v3/` — hard fail if unreachable

**Plan mapping:** "Phase 5 — Validate adoption: 4 checks with hard/soft semantics; openstackclient pod; FAILURES counter"

---

## Full Sync Execution Flow

```
=== SEGMENT A ===

[PreSync -2]  cert-import RBAC          → SA + Role + RoleBinding
[PreSync -1]  cert-import Job           → SSH 17.1 → fetch CA + fernet/cred keys
                                           → write rootca-internal / combined-ca-bundle / keystone Secrets
[Sync w15]    Issuer rootca-internal    → cert-manager signing CA from 17.1 FreeIPA
[Sync w20]    OSCP back-ends           → galera(2) + rabbitmq(2) + memcached + dns; OVN+APIs disabled

[MANUAL GATE] Phase 2b — stop 17.1 services
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

=== SEGMENT B ===

[PreSync -2]  db-migrate RBAC           → SA + Role + RoleBinding
[PreSync -1]  db-migrate Job            → dump 17.1 DBs + restore into RHOSO Galera
                                           rename map: ovs_neutron→neutron, nova→nova_cell1
                                           multi-galera: cell1 DBs → openstack-cell1-galera-0
[PreSync  0]  ovn-copy Job              → ovsdb-tool cluster-to-standalone (NB+SB)
                                           create PVCs (ovndbcluster-nb/sb-…-0)
                                           helper pod → oc cp ovnnb_db.db / ovnsb_db.db
[Sync w10]    OSCP full adopt          → OVN enabled (loads migrated PVCs) + all APIs enabled

[MANUAL GATE] Phase 4-pre — stop 17.1 nova-compute ★ POINT OF NO RETURN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

=== SEGMENT C ===

[Sync  w-6]  nncp-derive RBAC          → SA nncp-derive + Role + ClusterRole + Bindings
[PreSync w-5] nncp-derive Job          → SSH each compute via undercloud ProxyJump
                                           read tripleo_config.yaml + ovs-vsctl list Open .
                                           apply per-node NNCP CRs
                                           write nncp-derived-config ConfigMap
[Sync  w10]  adoption-jobs RBAC        → SA adoption-jobs + Role for PostSync Jobs
[Sync  w10]  NNCP (fallback)           → NMState: bond0 + VLANs 20/21/22 (static example)
[Sync  w10]  nova-cells-global-config  → disable_compute_service_check_for_ffu=True
[Sync  w15]  NodeSet compute           → preProvisioned + 16 services; SetupReady→True
[Sync  w16]  Deployment pre-validate  → servicesOverride: [pre-adoption-validation] (~2-5 min)
[Sync  w17]  nodeset-patch Job         → read nncp-derived-config → patch NodeSet:
                                           fixedIPs (internalapi/storage/tenant preserved from 17.1)
                                           edpm_ovn_bridge_mappings (from actual OVS config)
[Sync  w18]  Deployment tripleo-cleanup → servicesOverride: [tripleo-cleanup] (~2-5 min)
[Sync  w20]  Deployment adopt          → FULL Ansible run; no servicesOverride (~15-40 min)
[Sync  w30]  Deployment FFU            → servicesOverride: [nova-cell1]; nova FFU only
[Sync  w35]  NodeSet networker         → edpm_enable_chassis_gw: true; SetupReady→True
[Sync  w40]  Deployment networker      → servicesOverride: [configure-network, validate-network, ovn, neutron-metadata]
[PostSync w0] ffu-post-steps           → patch OSCP: set disable_compute_service_check_for_ffu=false
                                           wait OSCP Ready (~10 min)
                                           nova-manage db online_data_migrations (cell0 + cell1)
[PostSync w1] nova-discover-hosts      → nova-manage cell_v2 discover_hosts
[PostSync w2] neutron-agent-cleanup    → openstack network agent delete <stale ovn-controller-gateway agents>
[PostSync w3] adoption-validate        → endpoint list (hard) + server list (soft) +
                                           neutron-ovn-metadata-agent alive (hard) + keystone probe (hard)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
=== POST-ADOPTION CLEANUP ===

[Commit]  Remove disable_compute_service_check_for_ffu from Segment B OSCP overlay
[Resync]  argocd app sync openstack-adopt-segb  → nova resumes normal version enforcement
```

---

## File-to-Plan Cross-Reference Table

| File | Plan Section | Wave | Bucket |
|---|---|---|---|
| [segment-a/phase1-cert-import-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase1-cert-import-rbac.yaml) | §Phase 1 — cert-import RBAC | PreSync -2 | 🟡 |
| [segment-a/phase1-cert-import-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase1-cert-import-job.yaml) | §Phase 1 — cert-import Job | PreSync -1 | 🟡 |
| [segment-a/phase1-issuer.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase1-issuer.yaml) | §Phase 1 — Issuer rootca-internal | 15 | 🟢 |
| [segment-a/phase2a-controlplane.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-a/phase2a-controlplane.yaml) | §Phase 2a — back-end OSCP | 20 | 🟢 |
| [segment-b/phase2c-db-migrate-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase2c-db-migrate-rbac.yaml) | §Phase 2c — db-migrate RBAC | PreSync -2 | 🟡 |
| [segment-b/phase2c-db-migrate-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase2c-db-migrate-job.yaml) | §Phase 2c — db-migrate Job | PreSync -1 | 🟡 |
| [segment-b/phase2c-ovn-copy-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase2c-ovn-copy-job.yaml) | §Phase 2c — ovn-copy Job | PreSync 0 | 🟡 |
| [segment-b/phase3-controlplane.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-b/phase3-controlplane.yaml) | §Phase 3 — full OSCP | 10 | 🟢 |
| [segment-c/phase4-nncp-derive-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nncp-derive-rbac.yaml) | §C-0a — NNCP derive RBAC | -6 | 🟡 |
| [segment-c/phase4-nncp-derive-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nncp-derive-job.yaml) | §C-0b — nncp-derive Job | PreSync -5 | 🟡 |
| [segment-c/phase4-nncp.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nncp.yaml) | §C-1a — NNCP (static fallback) | 10 | 🟢 |
| [segment-c/phase4-nova-cells-config.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nova-cells-config.yaml) | §C-1b — nova-cells-global-config | 10 | 🟢 |
| [segment-c/phase4-postsync-rbac.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-postsync-rbac.yaml) | §C-1b — adoption-jobs RBAC | 10 | 🟡 |
| [segment-c/phase4-nodeset-compute.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nodeset-compute.yaml) | §C-2 — NodeSet adopted-compute | 15 | 🟢 |
| [segment-c/phase4-deployment-prevalidate.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-prevalidate.yaml) | §C-2a — DataPlaneDeployment pre-adoption-validation | 16 | 🟡 |
| [segment-c/phase4-nodeset-patch-job.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nodeset-patch-job.yaml) | §C-2b — nodeset-patch Sync hook Job | 17 | 🟡 |
| [segment-c/phase4-deployment-cleanup.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-cleanup.yaml) | §C-2c — DataPlaneDeployment tripleo-cleanup | 18 | 🟡 |
| [segment-c/phase4-deployment-adopt.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-adopt.yaml) | §C-3 — DataPlaneDeployment adopt | 20 | 🟡 |
| [segment-c/phase4-deployment-ffu.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-ffu.yaml) | §C-4 — DataPlaneDeployment FFU | 30 | 🟡 |
| [segment-c/phase4-nodeset-networker.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-nodeset-networker.yaml) | §C-5 — NodeSet openstack-networker | 35 | 🟢 |
| [segment-c/phase4-deployment-networker.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase4-deployment-networker.yaml) | §C-6 — DataPlaneDeployment networker-deployment | 40 | 🟡 |
| [segment-c/phase5-postsync-ffu.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase5-postsync-ffu.yaml) | §C-7a — ffu-post-steps Job | PostSync 0 | 🟡 |
| [segment-c/phase5-postsync-jobs.yaml](../gitops-examples_pkomarov/environments/cifmw-demo/adoption/segment-c/phase5-postsync-jobs.yaml) | §C-7b — nova-discover + neutron-agent-cleanup + adoption-validate | PostSync 1/2/3 | 🟡 |
