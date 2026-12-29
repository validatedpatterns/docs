# GitOps Adoption Segments — Action Plan

## Context

The adoption workflow (OSPRH-28276 / OSPRH-16833) migrates OSP 17.1 → RHOSO 18 using three ArgoCD segment Applications, each with auto-sync OFF. Manual steps (Phase 0, 2b, 4-pre) are unchanged. This plan covers only the GitOps RHOSO-18 side: what files to create, how sync waves and health checks are arranged within each segment, and what imperative Jobs are needed so each segment runs to completion without human intervention after the initial `argocd app sync` trigger.

No adoption-specific content exists yet in either `rhos-gitops/examples` or `openstack-k8s-operators/gitops`. Everything described here is net-new.

**Phase 0 manual prerequisites** (must be complete before triggering Segment A):
- Backups, RHEL 9.2 on Compute nodes, OVS→OVN migration, 17.1.4+
- `systemd-container` installed and `systemd-machined` running on every Compute host (guide p.18)
- Pacemaker monitoring disabled on Compute nodes if Instance HA is in use (guide p.73)

Reference: `/home/pkomarov/Documents/rhoso-migrate-18-0-pdf_17_to_18_adoption.pdf` (19 MB local copy) and `vp_docs/gitops-adoption-plan.md` §3–§11.

---

## Repo layout — new files

All adoption overlays live in `rhos-gitops/examples` under a new path:

```
environments/cifmw-demo/adoption/
  kustomization.yaml          # top-level adoption overlay (not used directly by ArgoCD;
                              # each segment App points at its own sub-path below)
  segment-a/
    kustomization.yaml
  segment-b/
    kustomization.yaml
  segment-c/
    kustomization.yaml
  jobs/
    cert-import/
      job.yaml                # Phase 1 — PreSync hook
    db-migrate/
      job.yaml                # Phase 2c — PreSync hook
    ovn-copy/
      job.yaml                # Phase 2c — PreSync hook (runs after db-migrate)
    nova-discover-hosts/
      job.yaml                # Phase 4 FFU step 8 — PostSync hook (discover_hosts)
    ovn-gw-migrate/
      job.yaml                # Phase 4 — PostSync hook (OPTIONAL: reclaim Controller hardware)
    validate/
      job.yaml                # Phase 5 — PostSync hook
```

Three new ArgoCD Application CRs (one per segment) are added to the VP override in `internal_vp/overrides/values-rhoso-gitops.yaml`:

```yaml
openstack-adopt-sega:
  repoURL: "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"
  path: "environments/cifmw-demo/adoption/segment-a"
  targetRevision: "main"
  syncPolicy: {}             # auto-sync OFF (omit automated block entirely)

openstack-adopt-segb:
  repoURL: "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"
  path: "environments/cifmw-demo/adoption/segment-b"
  targetRevision: "main"
  syncPolicy: {}

openstack-adopt-segc:
  repoURL: "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"
  path: "environments/cifmw-demo/adoption/segment-c"
  targetRevision: "main"
  syncPolicy: {}
```

---

## Sync mechanics common to all segments

- All resources inherit the upstream `components/argocd/annotations` component wave table (Namespaces → OperatorGroup → Subscription → OpenStackControlPlane → DataPlaneNodeSet → DataPlaneDeployment).
- PreSync hook Jobs run before ANY Sync-phase resource regardless of wave. They exit 0 on success; non-zero aborts the entire sync.
- PostSync hook Jobs run after all Sync-phase resources are Synced AND Healthy.
- `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation` on every hook Job (idempotent re-run).
- Migrated data resources annotated `argocd.argoproj.io/sync-options: Prune=false` to prevent accidental deletion.
- Health checks already defined in `internal_vp/values-global.yaml` (ported from upstream `openshift-gitops.deploy/enable/argocd-openshift-gitops.yaml`):
  - `OpenStackControlPlane` — `Ready == True`
  - `OpenStackDataPlaneNodeSet` — `SetupReady == True` (NOT Ready — would deadlock wave progression)
  - `OpenStackDataPlaneDeployment` — `Ready == True`
  - `SecretStore` — `Ready == True`
  - `VaultConnection` / `VaultAuth` — `status.valid == true`

---

## Segment A — `adoption-segA` (Phases 1 + 2a)

**Trigger:** human runs `argocd app sync openstack-adopt-sega` after Phase 0 prereqs pass.
**Ends at:** manual gate — human performs Phase 2b (stop 17.1 services).

### Phase 1 — TLS-e cert migration

**Problem:** 17.1 uses TLS-everywhere certs that must be re-used in RHOSO (same endpoints, same cert material). Certs must land in OCP Secrets before any OpenStack service starts.

**Actions:**

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| PreSync hook | `Job` | `cert-import` | 🟡 | Job exits 0 |
| 15 | `Issuer` | `rootca-internal` | 🟢 | cert-manager Issuer Ready |

**`cert-import` Job (PreSync hook) does:**
1. SSH to 17.1 undercloud using `undercloud-ssh-key` Secret (created by the `adoption-prereq` CI job before the sync)
2. Fetch TLS-e CA cert+key from FreeIPA NSSDB (`pki-server cert-export caSigningCert` → `openssl pkcs12`)
3. Fetch Keystone fernet keys (`puppet-generated/keystone/etc/keystone/fernet-keys/{0,1}`) and credential keys (`credential-keys/{0,1}`) — TripleO OSP 17.1 paths (guide p.136)
4. Write directly to 3 OCP Secrets via `oc apply --server-side --force-conflicts`:
   - `rootca-internal` (`kubernetes.io/tls`) — read by the cert-manager Issuer at wave 15
   - `combined-ca-bundle` (`Opaque`) — CA trust bundle for RHOSO services
   - `keystone` (`Opaque`, keys: `FernetKeys0/1`, `CredentialKeys0/1`) — exact names the keystone operator expects
5. Exit 0 on success; fails loud if 17.1 is unreachable or any cert/key is missing

No Vault intermediary: the undercloud is reachable throughout Segment A (17.1 is still running), so the Job writes OCP Secrets directly. ESO ExternalSecrets are not used for adoption cert import.

**`Issuer` CR** (`rootca-internal`) tells cert-manager to use the `rootca-internal` Secret as the signing CA for all RHOSO service certificates. Labels required: `osp-rootca-issuer-public: ""`, `osp-rootca-issuer-internal: ""`, `osp-rootca-issuer-libvirt: ""`, `osp-rootca-issuer-ovn: ""` (guide p.77). Without this Issuer, cert-manager cannot issue certificates post-adoption.

### Phase 2a — Back-end services + Ceph

**Problem:** Deploy the RHOSO control-plane back-ends (Galera DB, RabbitMQ, Ceph client) configured to use 17.1 data — but with 17.1 services still running. This is preparatory only; OpenStack services are not enabled yet.

**Actions:**

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| 20 | `OpenStackControlPlane` | `openstack` | 🟢 | Backend conditions `True` (see note — NOT `Ready`) |

> **Expected Seg A end-state:** `Ready: Unknown` and `ClientReady: Unknown` are expected and not
> a fault. The openstackclient needs the `openstack-config` ConfigMap which Keystone creates;
> Keystone is intentionally disabled in Seg A. ArgoCD shows `Progressing` (not Healthy) as a result.
> Both conditions resolve automatically when Seg B enables Keystone.
>
> **To confirm Seg A is complete**, check the four backend conditions (all must be `True`):
> - `OpenStackControlPlaneDNSReadyCondition`
> - `OpenStackControlPlaneMariaDBReady` ← Galera (operator kept old name despite `mariadb`→`galera` rename)
> - `OpenStackControlPlaneMemcachedReady`
> - `OpenStackControlPlaneRabbitMQReady`
>
> Full check command: see E.2.7 in `gitops-adoption-execution-plan.md`.

**`OpenStackControlPlane` CR (back-end overlay) has:**
- All OpenStack API services (`enabled: false`) — only back-end infrastructure enabled
- `dns` enabled (required early alongside back-ends — guide p.87)
- `galera` enabled with per-cell instances (openstack, openstack-cell1, openstack-cell2, etc.)
- `memcached` enabled
- `rabbitmq` enabled with per-cell instances
- `ovn.enabled: false` — OVN is NOT deployed in Segment A (adoption guide p.87-92 explicitly requires only DNS, Galera, Memcached, RabbitMQ to be enabled). OVN DB clusters are started in Segment B Phase 2c after the `ovn-copy` Job has populated the PVCs with migrated 17.1 NB/SB data.
- `ceph` client config matching 17.1 Ceph cluster credentials and IPs
- All hostnames and IPs matching 17.1 (IPAM preservation — guide p.19)
- `sync-options: Prune=false` on this CR

Segment A sync completes → ArgoCD shows `openstack-adopt-sega` as `Synced` / `Progressing` (Progressing is expected — see note above).
Human then performs Phase 2b (manual) then triggers Segment B.

---

## Segment B — `adoption-segB` (Phases 2c + 3)

**Trigger:** human runs `argocd app sync openstack-adopt-segb` after Phase 2b (17.1 services stopped, downtime window open).
**Ends at:** manual gate — human performs Phase 4-pre (stop 17.1 compute — ★ POINT OF NO RETURN).

### Phase 2c — DB + OVN migration (~12 min, APIs offline)

**Problem:** 17.1 databases must be dumped and restored into RHOSO MariaDB, and OVN northbound/southbound data must be copied. This happens inside the downtime window. APIs are offline for ~12 min.

**Actions:**

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| PreSync hook -1 | `Job` | `db-migrate` | 🟡 | Job exits 0 (~10 min) |
| PreSync hook 0 | `Job` | `ovn-copy` | 🟡 | Job exits 0 (~5 min) |
| 10 | `OpenStackControlPlane` | `openstack` (full adopt) | 🟢 | `Ready == True` |

> **OVN PVC creation:** The `ovn-copy` PreSync Job creates the OVN PVCs itself via `oc apply` before populating them (adoption guide p.129, step 2). No separate PVC resources needed in the Segment B overlay. **Open question 6: RESOLVED** — PVCs are created inside the Job.

**`db-migrate` Job does:**
1. **Pre-flight checks (adoption guide p.119-121) before any dump:**
   - Connectivity: `SELECT 1` against the 17.1 Galera VIP — fails loud if unreachable
   - Galera sync: `SHOW GLOBAL STATUS LIKE 'wsrep_local_state_comment'` — exits 1 if not `Synced` (cluster mid-rebalance means partial dump)
   - Integrity: `mysqlcheck --all-databases` — exits 1 if any table is corrupt (`NOK > 0`)
2. Runs as a Pod with the `mariadb` image annotated to the `internalapi-static` network (`k8s.v1.cni.cncf.io/networks: internalapi-static`) so it can reach the 17.1 MariaDB Galera VIP directly (guide p.82 — NOT SSH-based dump)
3. For each 17.1 service DB (keystone, nova, nova_api, nova_cell0, neutron, glance, cinder, heat, designate): `mysqldump` from `SOURCE_MARIADB_IP[default]` (Galera cluster VIP), restore into RHOSO MariaDB
4. Run per-DB schema sync commands as required by adoption guide ch.5
5. Exit 0 only if all DBs restored successfully; needs BGP route if environment uses BGP (guide p.81 note)

**`ovn-copy` Job does (guide p.127-131 — uses `ovsdb-tool`, NOT `ovn-nbctl`):**
1. SSH to 17.1 Controller: run `ovsdb-tool cluster-to-standalone` on both NB and SB DB files to convert from cluster format to standalone (at `/var/lib/openvswitch/ovn/ovnnb_db.db` and `ovnsb_db.db`)
2. `scp` the converted `.db` files from Controller to the Job Pod at `/tmp/ovn_adoption_dbs/`
3. Create OVN PVCs (`ovndbcluster-nb-etc-ovn-ovsdbserver-nb-0`, `ovndbcluster-sb-etc-ovn-ovsdbserver-sb-0`) via `oc apply` (10G each, `local-storage` class)
4. Create a helper pod (`ovn-copy-data`) mounting both PVCs, copy `.db` files into PVC volumes via `oc cp`
5. Delete the helper pod; clean up local temp files
6. Exit 0 on success — the OSCP at wave 10 then enables OVN DB clusters which auto-load the migrated data from the PVCs and form a 3-replica cluster

### Phase 3 — Control-plane adoption (~21 min)

**Problem:** Enable all RHOSO OpenStack API services in correct order, each picking up the migrated DB. Services must come up healthy in dependency order (keystone first, then services that depend on keystone tokens).

**Actions:**

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| 10 | `OpenStackControlPlane` | `openstack` | 🟢 | `Ready == True` |

**`OpenStackControlPlane` CR (full adopt overlay) enables services in order via sync waves on per-service patches or in one CR with all services enabled.** The operator drives the per-service ordering internally. The CR must:
- Enable all services in adoption order (guide p.135): keystone, barbican, neutron, **swift** (service adoption — p.170), glance, placement, nova, cinder, horizon, manila, heat, octavia, telemetry, designate
- All endpoint URLs matching 17.1 (same IPs/hostnames — guide p.19 IPAM preservation)
- Point each service at the migrated DB
- `spec.keystone.template.secret: osp-secret` — service passwords from `osp-secret` (set in Phase 0)
- Keystone uses existing fernet+credential keys from Phase 1 `keystone` Secret — not regenerated
- `ovn.enabled: true` with `ovnDBCluster` NB+SB config and `ovnNorthd.replicas: 1` — OVN DB clusters start and auto-load migrated data from the PVCs populated by the `ovn-copy` PreSync Job; Northd is enabled in the same OSCP (adoption guide p.131-132, steps 8+11 combined into one declarative apply)
- `sync-options: Prune=false` on this CR

Once `OpenStackControlPlane` reaches `Ready == True`, Segment B is Synced+Healthy.
Human then performs Phase 4-pre (manual, ★ PONR) then triggers Segment C.

---

## Segment C — `adoption-segC` (Phases 4 + 5)

**Trigger:** human runs `argocd app sync openstack-adopt-segc` after Phase 4-pre (17.1 compute stopped). No rollback from this point.
**Ends at:** Phase 5 validate Job succeeds — adoption complete.

### Phase 4 — Data-plane adoption (~60 min)

**Problem:** Re-register 17.1 compute nodes as EDPM (External Data Plane Management) nodes under RHOSO, run Ansible to deploy EDPM services, then perform FFU, networker migration, and OVN chassis cleanup.

**Actions:**

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| PreSync -6 | RBAC | `nncp-derive` SA/Role/ClusterRole | 🟡 | RBAC applied |
| PreSync -5 | `Job` | `nncp-derive` | 🟡 | Job exits 0 (derives NNCPs from 17.1 compute nodes; writes `nncp-derived-config` ConfigMap) |
| 10 | RBAC | `adoption-jobs` SA/Role | 🟡 | RBAC applied |
| 10 | `NodeNetworkConfigurationPolicy` | per-node NNCPs (fallback) | 🟢 | NNCP `Available == True` |
| 10 | `ConfigMap` | `nova-cells-global-config` | 🟢 | Synced |
| 15 | `OpenStackDataPlaneNodeSet` | `adopted-compute` | 🟢 | NodeSet `SetupReady == True` |
| 16 | `OpenStackDataPlaneDeployment` | `pre-adoption-validation` | 🟡 | Deployment `Ready == True` |
| 17 | `Job` (Sync hook) | `nodeset-patch` | 🟡 | Job exits 0 (patches NodeSet with fixedIPs + bridge mappings from ConfigMap) |
| 18 | `OpenStackDataPlaneDeployment` | `tripleo-cleanup` | 🟡 | Deployment `Ready == True` |
| 20 | `OpenStackDataPlaneDeployment` | `adopt-deployment` | 🟡 | Deployment `Ready == True` (~40-60 min) |
| 30 | `OpenStackDataPlaneDeployment` | `ffu-deployment` | 🟡 | Deployment `Ready == True` |
| 35 | `OpenStackDataPlaneNodeSet` | `openstack-networker` | 🟢 | NodeSet `SetupReady == True` |
| 40 | `OpenStackDataPlaneDeployment` | `networker-deployment` | 🟡 | Deployment `Ready == True` |
| PostSync 0 | `Job` | `ffu-post-steps` | 🟡 | Job exits 0 (patch OSCP: remove FFU workaround; `nova-manage db online_data_migrations` on cell0+cell1) |
| PostSync 1 | `Job` | `nova-discover-hosts` | 🟡 | Job exits 0 |
| PostSync 2 | `Job` | `neutron-agent-cleanup` | 🟡 | Job exits 0 (delete stale `ovn-controller-gateway` Neutron agents) |
| PostSync 3 | `Job` | `adoption-validate` | 🟡 | Job exits 0 |

**`nncp-derive` PreSync Job (wave -5) does:**
- SSHes to each 17.1 compute node via undercloud ProxyJump
- Reads `/etc/os-net-config/tripleo_config.yaml` (NIC names, bond members, VLAN IDs) and `ovs-vsctl list Open .` (bridge mappings)
- Applies per-node `NodeNetworkConfigurationPolicy` CRs matching the 17.1 network layout
- Writes `nncp-derived-config` ConfigMap with per-node IPs and bridge name, consumed by the wave-17 `nodeset-patch` Job
- `compute_node_ips` in `adopt-params` ConfigMap (space-separated ctlplane IPs) drives node discovery

**`nodeset-patch` Sync hook Job (wave 17) does:**
- Reads `nncp-derived-config` ConfigMap written by the PreSync job
- Builds a merge-patch with `fixedIP` entries for internalapi/storage/tenant (preserves 17.1 IPs so OVN Geneve tunnels do not break after IPAM re-allocation)
- Patches `edpm_ovn_bridge_mappings` to match the actual OVS config on the compute nodes
- Gracefully exits 0 with a warning if `nncp-derived-config` is absent (manual fixedIP fallback)

**`OpenStackDataPlaneNodeSet` CR (`adopted-compute`) has:**
- `preProvisioned: true` — tells EDPM the nodes already exist; do not provision from scratch
- Node entries matching 17.1 compute hostnames and IPs exactly (`ansibleUser: tripleo-admin`)
- fixedIPs patched in by the wave-17 `nodeset-patch` Job (internalapi/storage/tenant preserved from 17.1)
- `spec.services` list (adoption variant — differs from greenfield by including `reboot-os`):
  `redhat, bootstrap, download-cache, configure-network, validate-network, install-os, configure-os, ssh-known-hosts, run-os, reboot-os, install-certs, ovn, neutron-metadata, libvirt, nova-$CELL, telemetry`
- Per-cell `OpenStackDataPlaneService` CR (`nova-$CELL`) with `edpmServiceType: nova`, `playbook: osp.edpm.nova`, referencing `nova-cells-global-config` ConfigMap (sets `disable_compute_service_check_for_ffu=true`) and `nova-migration-ssh-key` secret
- Key `ansibleVars`: `edpm_bootstrap_command: sudo rm -f /run/virtlogd.pid`, `edpm_ovs_packages: [openvswitch3.3]` (no OVS major upgrade), `edpm_network_config_nmstate: false`

**`OpenStackDataPlaneDeployment` CR** (`adopt-deployment`) triggers Ansible runs across all adopted compute nodes. Health check gates on `Ready == True`.

**Phase 4 continues with FFU and Networker adoption as additional Sync-phase CRs (not PostSync Jobs):**

FFU (Fast-Forward Upgrade) — runs after initial DataPlaneDeployment is Ready:

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| 30 | `OpenStackDataPlaneDeployment` | `ffu-deployment` | 🟡 | Deployment `Ready == True` |

The FFU DataPlaneDeployment uses `servicesOverride: [nova-cell1]` to run only the nova FFU Ansible (upgrade nova-compute packages + config). The `disable_compute_service_check_for_ffu` flag in the OSCP does NOT need to be removed before this Deployment runs — the FFU Ansible is independent of that operator flag. The flag is cleaned up via a post-adoption Segment B resync after validate passes (see Post-adoption cleanup section).

Networker adoption — runs after FFU; targets 17.1 Controller/Networker nodes:

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| 35 | `OpenStackDataPlaneNodeSet` | `openstack-networker` | 🟢 | NodeSet `SetupReady == True` |
| 40 | `OpenStackDataPlaneDeployment` | `networker-deployment` | 🟡 | Deployment `Ready == True` |

Networker NodeSet services (no libvirt/nova — Networker nodes only):
`redhat, bootstrap, download-cache, configure-network, validate-network, install-os, configure-os, ssh-known-hosts, run-os, install-certs, ovn, neutron-metadata`
Key var: `edpm_enable_chassis_gw: true` (marks nodes as OVN gateway chassis).

**PostSync Jobs (run after all Sync-phase resources including FFU + Networker Deployments are Ready):**
- **PostSync 0 — `ffu-post-steps`**: Two-step cleanup/migration job (`backoffLimit: 3`):
  1. Patches the OSCP to clear `disable_compute_service_check_for_ffu=True` on all nova templates (apiServiceTemplate, metadataServiceTemplate, schedulerServiceTemplate, cell0/cell1 conductorServiceTemplate) — restores normal nova version-enforcement after FFU
  2. Runs `nova-manage db online_data_migrations` on both nova-cell0-conductor and nova-cell1-conductor pods — required after FFU before `discover_hosts` (guide ch.5 FFU post-steps)
- **PostSync 1 — `nova-discover-hosts`**: `nova-manage cell_v2 discover_hosts --verbose` — maps adopted computes into Nova cells DB
- **PostSync 2 — `neutron-agent-cleanup`**: Deletes stale `ovn-controller-gateway` Neutron agent DB entries for old 17.1 controller nodes. OVN chassis re-registration is **automatic** when the EDPM `ovn` service starts on the networker node (wave 40) — no `ovn-nbctl` intervention needed. The stale Neutron records are what cause scheduler noise and must be cleaned up. (Framework reference: `data-plane-adoption/tests/roles/dataplane_adoption/tasks/neutron_agents_cleanup.yaml`)
- **PostSync 3 — `adoption-validate`**: End-to-end smoke test using the pre-deployed openstackclient pod (no pip install):
  1. `openstack endpoint list --interface internal` — hard fail (service catalog must be populated)
  2. `openstack server list --all-projects` — soft warn (may be empty on fresh adoption)
  3. neutron-ovn-metadata-agent alive check — hard fail
  4. keystone internal ClusterIP HTTP probe — hard fail

### Phase 5 — Validate adoption

| Wave | Kind | Name | Bucket | Blocks until |
|------|------|------|--------|-------------|
| PostSync hook | `Job` | `adoption-validate` | 🟡 | Job exits 0 |

**`adoption-validate` Job does:**
1. `openstack server list` — existing 17.1 instances visible in RHOSO
2. `openstack volume list` — volumes accessible
3. `openstack network list` — networks present with correct IPs
4. `openstack image list` — Glance images intact
5. Ping test through a floating IP on a running instance
6. Exit 0 only if ALL checks pass; failure leaves adoption in a known state for diagnosis

### Post-adoption cleanup — Segment B resync

**Trigger:** `adoption-validate` Job exits 0 (adoption confirmed complete).
**Purpose:** Remove adoption-only flags from the OSCP that are no longer needed post-FFU.

After validate passes, commit a cleanup version of Segment B's OSCP overlay to Git with `disable_compute_service_check_for_ffu` removed (the flag was needed during the mixed-version FFU window; leaving it permanently means nova never enforces compute-service version parity). Then re-sync Segment B:

```
argocd app sync openstack-adopt-segb
```

Segment B still owns the OSCP throughout — no ownership conflict. The resync applies the cleaned-up OSCP; nova resumes normal version enforcement. This is the last step of the adoption workflow.

**What the cleanup commit removes from Segment B's OSCP overlay:**
- `nova.template.cellTemplates.cell*.novaComputeTemplates.*.disableComputeServiceCheck: true` (or equivalent field path for `disable_compute_service_check_for_ffu`)

---

## Summary of new ArgoCD Application sync sequence

```
[Manual: Phase 0 prereqs]
        ↓
argocd app sync openstack-adopt-sega
  PreSync:  cert-import Job (writes rootca-internal, combined-ca-bundle, keystone Secrets directly)
  Sync:     Issuer rootca-internal (wave 15) → OpenStackControlPlane back-ends (wave 20)
  Wait:     OpenStackControlPlane Ready == True
        ↓
[Manual: Phase 2b — stop 17.1 services]
        ↓
argocd app sync openstack-adopt-segb
  PreSync:  db-migrate Job (wave -1) → ovn-copy Job (wave 0)
            (ovn-copy creates OVN PVCs, populates with 17.1 NB/SB data)
  Sync:     OpenStackControlPlane full adopt overlay (wave 10)
            (enables all API services + OVN DB clusters + ovnNorthd=1)
  Wait:     OpenStackControlPlane Ready == True
        ↓
[Manual: Phase 4-pre — stop 17.1 compute  ★ POINT OF NO RETURN]
        ↓
argocd app sync openstack-adopt-segc
  PreSync:  nncp-derive RBAC (wave -6)
            nncp-derive Job (wave -5) — SSH to computes, apply NNCPs, write nncp-derived-config
  Sync:     NNCPs fallback (w10) + nova-cells-config (w10) + adoption-jobs RBAC (w10)
            → NodeSet adopted-compute (w15)
            → pre-adoption-validation Deployment (w16)
            → nodeset-patch Job (w17) — patch NodeSet: fixedIPs + correct OVS bridge name
            → tripleo-cleanup Deployment (w18)
            → DataPlaneDeployment adopt (w20)
            → DataPlaneDeployment FFU (w30)
            → NodeSet openstack-networker (w35) → DataPlaneDeployment networker-deployment (w40)
  Wait:     each Deployment Ready == True in wave order
  PostSync: ffu-post-steps Job (w0 — patch OSCP + nova-manage db online_data_migrations)
            nova-discover-hosts Job (w1 — FFU step 8)
            neutron-agent-cleanup Job (w2 — delete stale ovn-controller-gateway agents)
            adoption-validate Job (w3)
        ↓
[commit cleanup to Segment B overlay: remove disable_compute_service_check_for_ffu]
        ↓
argocd app sync openstack-adopt-segb   ← post-adoption cleanup resync
  Sync:     OpenStackControlPlane (cleaned-up overlay, flag removed)
  Adoption fully complete
```

---

## Open questions before implementation

1. **Source cloud SSH credentials**: RESOLVED. The `adoption-prereq` CI job runs before the ArgoCD sync and creates two resources in the `openstack` namespace: `undercloud-ssh-key` Secret (decoded from `UNDERCLOUD_SSH_KEY_B64` masked CI variable) and `adopt-params` ConfigMap (carrying `undercloud_host` + `undercloud_user` pipeline inputs). The `cert-import` Job mounts `undercloud-ssh-key` as a volume and reads connection params via `configMapKeyRef`. No Vault/ESO needed.

2. **Job runner image**: Jobs use `oc` CLI + `mysql` client + `ssh`. What base image? `registry.redhat.io/openshift4/ose-cli` covers `oc`; needs a custom image with `mysql-client` and OpenStack CLI for validate Job. Or run jobs via SSH to controller-0 (same pattern as `nova-discover-hosts` in MR !78).

3. **`OpenStackDataPlaneNodeSet` adoption mode**: RESOLVED. Adoption uses `preProvisioned: true` (not a separate `edpmServiceType: adoption` field — that does not exist). Services list is the full adoption set ending with `reboot-os, install-certs, ovn, neutron-metadata, libvirt, nova-$CELL, telemetry`. Per-cell `OpenStackDataPlaneService` CR uses `edpmServiceType: nova`, `playbook: osp.edpm.nova`. Networker NodeSet uses the shorter list (no libvirt/nova). Confirmed from adoption guide p.299-309.

4. **OSCP ownership boundary**: RESOLVED. Wave 25 OSCP patch removed from Segment C entirely. `disable_compute_service_check_for_ffu` does not need to be cleared before the FFU DataPlaneDeployment runs (the FFU Ansible is independent of that operator flag). Cleanup is deferred to a post-adoption Segment B resync after validate passes — Segment B owns the OSCP throughout, no conflict.

5. **OVN PVC creation timing**: RESOLVED. The `ovn-copy` PreSync Job creates the OVN PVCs itself via `oc apply` (adoption guide p.129, step 2) before populating them with the converted `.db` files. No separate PVC resources in the Segment B overlay needed. The Job is self-contained: create PVCs → helper pod → `oc cp` data → delete pod.

---

## Verification

1. Deploy full ci-framework adopting environment (hci.yml scenario on m37-09)
2. Confirm Segment A syncs: `argocd app get openstack-adopt-sega` shows Synced+Healthy; `cert-import` Job completed; `rootca-internal`/`combined-ca-bundle`/`keystone` Secrets present in `openstack` namespace; `OpenStackControlPlane` back-ends Ready
3. Perform Phase 2b manually; confirm 17.1 services stopped
4. Confirm Segment B syncs: `db-migrate` and `ovn-copy` Jobs completed; `OpenStackControlPlane` full adopt Ready
5. Perform Phase 4-pre manually
6. Confirm Segment C syncs in order: adopted-compute NodeSet SetupReady → adopt Deployment Ready → FFU Deployment Ready → networker NodeSet SetupReady → networker Deployment Ready; PostSync nova-discover-hosts Job exits 0; adoption-validate Job exits 0
7. Commit cleanup to Segment B overlay (remove `disable_compute_service_check_for_ffu`); re-sync Segment B; confirm OSCP goes Ready with flag absent
8. Final: `openstack server list` returns pre-existing 17.1 instances; nova version enforcement restored
