# Plan: Dual-env adoption setup on m37-09 (OSPRH-41043)

**Status:** Executing — Part A ✅ complete; Part B ✅ complete (2026-12-20); Part C ✅ complete via infrared (2026-12-23); Part D ✅ complete (2026-12-24); Part E ⬜ pending.

---

## Network topology — m37-09 hypervisor

```
  ┌────────────────────────────────────────────────────────────────────────────────┐
  │  rhos-m37-09  (bare-metal hypervisor)                                          │
  │                                                                                │
  │  Bridge: ocpbm          192.168.111.1/24   ← OCP masters' default gateway     │
  │  Bridge: management     172.16.0.1/24      ← infrared management (undercloud) │
  │  Bridge: data/ctlplane  192.168.24.254/24  ← overcloud ctlplane               │
  │  Bridge: external       10.0.0.1/24        ← overcloud external               │
  │  Bridge: cifmw-osp_trunk 192.168.122.1/24  ← (infrared OSD trunk, unused now) │
  │                                                                                │
  │  ┌─────────────────────────────────────────────────────────────────────────┐  │
  │  │  RHOSO 18 cluster (OCP)                                                 │  │
  │  │                                                                         │  │
  │  │  cifmw-ocp-master-0   192.168.111.10  (br-ex, default via .111.1)      │  │
  │  │  cifmw-ocp-master-1   192.168.111.11                                    │  │
  │  │  cifmw-ocp-master-2   192.168.111.12                                    │  │
  │  │                                                                         │  │
  │  │  cifmw-controller-0   (bastion: oc, argocd, dnsmasq, sushy-emulator)   │  │
  │  └─────────────────────────────────────────────────────────────────────────┘  │
  │                                                                                │
  │  ┌─────────────────────────────────────────────────────────────────────────┐  │
  │  │  OSP 17.1 (infrared)                                                    │  │
  │  │                                                                         │  │
  │  │  undercloud-0   mgmt 172.16.0.27   ctlplane 192.168.24.1 (gateway)     │  │
  │  │                                                                         │  │
  │  │  controller-0   ctlplane 192.168.24.6   external 10.0.0.108            │  │
  │  │  controller-1   ctlplane 192.168.24.40  external 10.0.0.113            │  │
  │  │  controller-2   ctlplane 192.168.24.34  external 10.0.0.146            │  │
  │  │                                                                         │  │
  │  │  compute-0      ctlplane 192.168.24.x                                  │  │
  │  │  compute-1      ctlplane 192.168.24.x                                  │  │
  │  └─────────────────────────────────────────────────────────────────────────┘  │
  └────────────────────────────────────────────────────────────────────────────────┘

  Adoption SSH path (OCP pod → OSP 17.1):
    OCP pod  ──[route: 172.16.0.0/24 via 192.168.111.1]──▶  undercloud-0 (172.16.0.27)
                                                                    │
                                                     ProxyJump via ctlplane (192.168.24.x)
                                                                    │
                                             ┌──────────┬──────────┤
                                        ctrl-0        ctrl-1    ctrl-2 / compute-{0,1}

  OCP masters need ONE static route: 172.16.0.0/24 via 192.168.111.1
  (undercloud is the jump host — controllers/computes are reached via ProxyJump)
```

---

## Context

JIRA: [OSPRH-41043](https://redhat.atlassian.net/browse/OSPRH-41043)

**Goal:** Dual environment on m37-09:
1. RHOSO 18 target — OpenStack CRs removed, operator still present, cluster healthy
2. OSP 17.1 source — HA overcloud (3 controllers + 3 computes) deployed via infrared, adoption-ready
3. VP GitOps pattern reconfigured from greenfield to adoption segment A/B/C layout
4. Phase 0 manual prereqs documented
5. Segments A/B/C armed for manual sync

---

## Current state of m37-09 (as of 2026-12-14)

| Resource | State |
|---|---|
| `cifmw-ocp-master-{0,1,2}` | Running — **never delete** |
| `cifmw-controller-0` | Running — **never delete** (bastion, dnsmasq, sushy, oc/argocd) |
| `cifmw-compute-zx098j1n-{0,1,2}` | Running — delete before OSP 17.1 step |
| `OpenStackControlPlane/openstack-control-plane` | Ready — **must delete** (PDF p.87: OSCP must NOT exist before adoption) |
| `OpenStackDataPlaneDeployment/data-plane-deploy` | Complete — **must delete** |
| `OpenStackDataPlaneNodeSet/unprovisioned-nodeset` | Ready — **must delete** |
| Galera PVCs | Exist — **must delete** (db-migrate requires empty databases) |
| ArgoCD VP apps | Auto-sync ON — will re-create deleted CRs if not reconfigured first |

---

## Part B: RHOSO 18 Preparation

### Why this order matters

**ArgoCD will immediately re-create any deleted CRs** because `openstack-controlplane` and
`openstack-dataplane` apps have auto-sync enabled in the VP pattern. The VP override
must be reconfigured (Part A) **before** deleting CRs, or the deletion becomes a loop.

**Recommended order: C → A → B**

---

### B.1: Disable greenfield VP apps before deleting CRs

**No upstream commit needed.** Patch the Pattern CR directly from controller-0.
The Pattern CR is `rhoso-gitops` in namespace `patterns-operator`.

```bash
# From controller-0 — disable the two greenfield apps via Pattern CR extraParameters
oc patch pattern rhoso-gitops -n patterns-operator --type=merge -p '{
  "spec": {
    "extraParameters": [
      {"name": "clusterGroup.applications.openstack-controlplane.enabled", "value": "false"},
      {"name": "clusterGroup.applications.openstack-dataplane.enabled", "value": "false"}
    ]
  }
}'
```

The patterns-operator picks this up and removes the two ArgoCD Applications.
Wait up to ~2 minutes for them to disappear. **In practice the patterns-operator
removes the apps from `status.applications` immediately but the ArgoCD Application CRs
may linger — if so, delete them directly:**

```bash
# From controller-0 — verify or force-remove the greenfield ArgoCD apps
PASS=$(oc get secret vp-gitops-cluster -n vp-gitops -o jsonpath='{.data.admin\.password}' | base64 -d)
HOST=$(oc -n vp-gitops get routes -o jsonpath='{.items[0].spec.host}')
argocd login --username admin --password ${PASS} ${HOST} --skip-test-tls --insecure
argocd app list | grep openstack
# Expected: openstack-operator, openstack-secrets remain; controlplane + dataplane gone

# If controlplane/dataplane apps still appear after ~2 min, delete them directly:
oc delete application openstack-controlplane openstack-dataplane -n vp-gitops
# This stops auto-sync without cascade-deleting the OSCP/NodeSet CRs
```

> **To undo later:** `oc patch pattern rhoso-gitops -n patterns-operator --type=json
> -p '[{"op":"remove","path":"/spec/extraParameters"}]'`

---

### B.2: Delete OpenStack CRs from controller-0

```bash
# 1. EDPM layer first (order matters — Deployment depends on NodeSet)
#    Use --all; resource names vary by deployment (greenfield may differ from adoption names)
oc delete openstackdataplanedeployment --all -n openstack
oc delete openstackdataplanenodeset --all -n openstack

# 2. Control plane (triggers OpenStack service teardown; can be fast if OSCP is in error state)
oc delete openstackcontrolplane --all -n openstack --wait=false

# 3. Verify CRs gone
oc get openstackcontrolplane,openstackdataplanenodeset,openstackdataplanedeployment -n openstack
# Expected: No resources found

# NOTE: If OSCP was in an error/Unknown state at deletion time, the operator's finalizers
# may not cascade-delete PVCs (OVN, RabbitMQ, Glance, etc.). See B.5 below.
```

---

### B.3: Delete Galera PVCs

Segment B runs `db-migrate` Jobs that import data from OSP 17.1 MariaDB into RHOSO 18
Galera clusters. These Jobs fail if the PVCs contain existing data from the greenfield deployment.

```bash
# From controller-0
oc get pvc -n openstack | grep -i galera
# Note exact PVC names, then delete:
oc delete pvc -n openstack -l app=galera
# Or individually by name if label selector doesn't work:
# oc delete pvc <names> -n openstack
```

---

### B.4: Destroy greenfield compute VMs (on m37-09 hypervisor)

```bash
# From local laptop — SSH to m37-09 as root
ssh -i ~/.ssh/id_ecdsa_new root@rhos-m37-09.rhosp.eng.rdu2.dc.redhat.com bash -s <<'EOF'
for vm in cifmw-compute-zx098j1n-0 cifmw-compute-zx098j1n-1 cifmw-compute-zx098j1n-2; do
  echo "=== destroying $vm ==="
  # Destroy if running; shut-off VMs can be skipped
  virsh destroy "$vm" 2>/dev/null || true
  # --nvram required for UEFI VMs; plain --remove-all-storage silently fails without it
  virsh undefine "$vm" --nvram 2>/dev/null || true
done

# Remove libvirt pool volumes (3 per VM = 9 total, in cifmw-pool)
for vol in cifmw-compute-zx098j1n-0-vol-0 cifmw-compute-zx098j1n-0-vol-1 cifmw-compute-zx098j1n-0-vol-2 \
           cifmw-compute-zx098j1n-1-vol-0 cifmw-compute-zx098j1n-1-vol-1 cifmw-compute-zx098j1n-1-vol-2 \
           cifmw-compute-zx098j1n-2-vol-0 cifmw-compute-zx098j1n-2-vol-1 cifmw-compute-zx098j1n-2-vol-2; do
  virsh vol-delete "$vol" --pool cifmw-pool 2>/dev/null || true
done

# Remove backing qcow2 files — these are plain files on disk, NOT in a virsh pool
# (actual path confirmed: /home/zuul/ci-framework-data/workload/)
rm -f /home/zuul/ci-framework-data/workload/compute-zx098j1n-{0,1,2}.qcow2

echo "=== final state ==="
virsh list --all
# Expected: ocp-master-{0,1,2} running, controller-0 running, computes gone
EOF
```

**After verification:**
```bash
ssh -i ~/.ssh/id_ecdsa_new root@rhos-m37-09.rhosp.eng.rdu2.dc.redhat.com \
  "virsh list --all; free -h | grep Mem; df -h /home | tail -1"
# Expected: ≥135 GB RAM free, computes gone, networks intact
```

**Networks to NEVER delete:** `cifmw-osp_trunk`, `ocpbm`, `ocppr`

---

### B.5: Delete orphaned PVCs in openstack namespace

If the OSCP was in an error/Unknown state when deleted (e.g. "DNS not started"), the
openstack-operator finalizers do not clean up non-Galera PVCs. These must be deleted
manually or they will conflict with the adoption deployment.

```bash
# From controller-0 — check and delete all remaining PVCs
oc get pvc -n openstack
# May show: ovndbcluster-{nb,sb}-x3, persistence-rabbitmq-{,cell1-}x3,
#           glance-glance-default-single-0, prometheus-metric-storage-db-..., swift-swift-storage-0

oc delete pvc --all -n openstack
```

---

## Part C: OSP 17.1 Environment Setup Assessment

### C.1: RHEL 9.4 base image (confirmed)

```
osp_base_img_url: "http://download.devel.redhat.com/released/rhel-9/RHEL-9/9.4.0/BaseOS/x86_64/images//rhel-guest-image-9.4-20240419.25.x86_64.qcow2"
```

The SHA256 is available in the mirror's `SHA256SUM` index — no need to download the full image:
```bash
curl -sL "http://download.devel.redhat.com/released/rhel-9/RHEL-9/9.4.0/BaseOS/x86_64/images/SHA256SUM" \
  | grep "rhel-guest-image-9.4-20240419.25.x86_64.qcow2"
# Output: SHA256 (...) = 650a0aaf2fdf76cca13475748f5d40df2ef5b313b3b153063820c96cbaf40a53
```

Fill both values into `custom/m37-09-adoption-vars.yml`:
```yaml
osp_base_img_url: "http://download.devel.redhat.com/released/rhel-9/RHEL-9/9.4.0/BaseOS/x86_64/images//rhel-guest-image-9.4-20240419.25.x86_64.qcow2"
osp_base_img_sha256: "650a0aaf2fdf76cca13475748f5d40df2ef5b313b3b153063820c96cbaf40a53"
```

### C.2: Full OSP 17.1 deployment workflow ✅ complete (2026-12-23)

**Result:** Heat stack `CREATE_COMPLETE`, all 5 overcloud nodes online (3 controllers +
2 computes). Full HA overcloud with all OpenStack services (Keystone, Nova, Neutron, Cinder,
Glance, Heat, Horizon, OVN) running via Pacemaker + Galera. SSH user is `tripleo-admin`
(not `heat-admin`). Actual node IPs (infrared management/ctlplane, NOT 192.168.122.x):

| Node | Management IP | Ctlplane IP | External IP |
|---|---|---|---|
| undercloud-0 | 172.16.0.27 | 192.168.24.1 (gateway) | — |
| controller-0 | 172.16.0.x | 192.168.24.6 | 10.0.0.108 |
| controller-1 | 172.16.0.x | 192.168.24.40 | 10.0.0.113 |
| controller-2 | 172.16.0.x | 192.168.24.34 | 10.0.0.146 |
| compute-0 | 172.16.0.x | 192.168.24.x | — |
| compute-1 | 172.16.0.x | 192.168.24.x | — |

> **Full procedure:** [osp17_deploy_infrared.md](osp17_deploy_infrared.md)
>
> That document covers all 10 infrared steps: virsh provision, undercloud install,
> overcloud provision, introspection, tag, overcloud deploy, cloud-config, workspace
> export; plus all known issues and step verification blocks.
>
> Quick reference — overcloudrc on undercloud as `stack`:
> ```bash
> ssh -i ~/.ssh/id_ecdsa_new root@rhos-m37-09.rhosp.eng.rdu2.dc.redhat.com \
>   -J '' 'ssh stack@172.16.0.27 "source ~/overcloudrc && openstack server list"'
> # SSH to controllers via undercloud as jump host (user: tripleo-admin):
> ssh -J stack@172.16.0.27 tripleo-admin@192.168.24.6
> ```


> **ci-framework approach** (not used on m37-09 — documented for reference only):
> The earlier attempt used `deploy-osp-adoption.yml` from ci-framework with custom patches
> and vars. Full procedure + all known issues (1–14) are in
> [osp17_deploy_cifmw.md](osp17_deploy_cifmw.md).

---

## Part A: VP Pattern Reconfiguration (greenfield → adoption)

### A.1: What must change in `vp-overrides/rhoso-18.yaml`

**Current state:** `openstack-controlplane` and `openstack-dataplane` apps point at
`environments/cifmw-demo/controlplane` and `environments/cifmw-demo/dataplane` with
`targetRevision: main` and auto-sync ON (VP default).

**Required state:** those two apps disabled; three adoption segment apps added with auto-sync OFF.

**File:** `gitops-examples_pkomarov/vp-overrides/rhoso-18.yaml`
**MR target:** `rhos-gitops/examples` main (upstream, not fork)

### A.2: Changes to `vp-overrides/rhoso-18.yaml`

Add `enabled: false` to the two greenfield apps, and append the three adoption apps:

```yaml
  # Greenfield apps — disable before adoption (keep section so it's easy to re-enable)
  openstack-controlplane:
    enabled: false
  openstack-dataplane:
    enabled: false

  # Adoption segment apps (auto-sync OFF — triggered manually)
  openstack-adopt-sega:
    repoURL: "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"
    path: "environments/cifmw-demo/adoption/segment-a"
    targetRevision: "feat/adoption-segment-a"
    syncPolicy: {}

  openstack-adopt-segb:
    repoURL: "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"
    path: "environments/cifmw-demo/adoption/segment-b"
    targetRevision: "feat/adoption-segment-a"
    syncPolicy: {}

  openstack-adopt-segc:
    repoURL: "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"
    path: "environments/cifmw-demo/adoption/segment-c"
    targetRevision: "feat/adoption-segment-a"
    syncPolicy: {}
```

> **Note:** The application names (`openstack-adopt-sega` etc.) and the override structure
> (`syncPolicy: {}`) must match the schema that the `rhoso-gitops` Helm chart's
> `clustergroup` chart version 0.9.* understands. Verify against an existing app entry in
> `values-standalone.yaml` before committing.

> **Note:** `feat/adoption-segment-a` is the branch on `rhos-gitops/examples` where
> Segments A/B/C kustomizations live (commit `57816ed`). This is MR !103's branch.
> Confirm the branch name is still correct before committing:
> ```bash
> cd /home/pkomarov/my_workspace/git-ops_links_dir/gitops-examples_pkomarov
> git branch -r | grep adopt
> ```

### A.3: Workflow to apply the VP change (no upstream commit needed)

Add the adoption segment apps via the same Pattern CR `extraParameters` mechanism:

```bash
# From controller-0 — add adoption segment apps (auto-sync OFF = syncPolicy: {})
oc patch pattern rhoso-gitops -n patterns-operator --type=merge -p '{
  "spec": {
    "extraParameters": [
      {"name": "clusterGroup.applications.openstack-controlplane.enabled", "value": "false"},
      {"name": "clusterGroup.applications.openstack-dataplane.enabled", "value": "false"},
      {"name": "clusterGroup.applications.openstack-adopt-sega.repoURL",
       "value": "https://gitlab.cee.redhat.com/rhos-gitops/examples.git"},
      {"name": "clusterGroup.applications.openstack-adopt-sega.path",
       "value": "environments/cifmw-demo/adoption/segment-a"},
      {"name": "clusterGroup.applications.openstack-adopt-sega.targetRevision",
       "value": "feat/adoption-segment-a"}
    ]
  }
}'
```

> **Note:** The exact `extraParameters` key paths depend on the `clustergroup` chart schema
> (chart version 0.9.*). Verify the schema before patching — it may require a different key
> format or a full `values-override.yaml` injection. An alternative is to point
> `vp_overrides_source` at a branch on `pkomarov/examples` (personal fork) where the
> override YAML is modified, avoiding any concern about upstream impact:
> ```bash
> oc patch pattern rhoso-gitops -n patterns-operator --type=merge -p '{
>   "spec": {
>     "extraParameters": [
>       {"name": "vp_overrides_source",
>        "value": "https://gitlab.cee.redhat.com/pkomarov/examples/-/raw/feat/adoption-vp-override/vp-overrides/rhoso-18.yaml"}
>     ]
>   }
> }'
> ```
> Then push the modified `rhoso-18.yaml` to `pkomarov/examples` on a branch — zero upstream impact.

**After patching:** ArgoCD reconciles within ~30s. Three adoption segment apps appear
(`OutOfSync`, auto-sync OFF). Proceed to Part B.2 (CR deletion).

---

## Part D: Phase 0 Manual Prereqs on OSP 17.1

Performed **after** OSP 17.1 is deployed and verified, **before** triggering Segment A.
Run from the undercloud as `stack` user (source `~/stackrc`).

### D.1: Verify OSP 17.1 minor version (must be 17.1.4+)

```bash
# From undercloud (ssh stack@172.16.0.27; source ~/overcloudrc for overcloud)
ssh stack@172.16.0.27 "source ~/stackrc && openstack orchestration service list | grep heat"
ssh stack@172.16.0.27 "rpm -q openstack-tripleo-heat-templates"
# Must show RHOSP 17.1.4+ release
```

### D.2: Verify RHEL 9.2 on all computes ✅

Official adoption guide §1.2 requires RHEL **9.2** on compute nodes. RHEL 9.4 is only
needed for the post-adoption FFU (§5.3), not for adoption itself.

```bash
# Verified 2026-12-24 — all 3 controllers + 2 computes are RHEL 9.2:
ssh -J tripleo-admin@172.16.0.27 tripleo-admin@192.168.24.6 "cat /etc/redhat-release"
# Red Hat Enterprise Linux release 9.2 (Plow) ✅
```

### D.3: OVS → OVN check ✅ N/A — OVN already deployed

Infrared deployed with geneve encapsulation (OVN). Confirmed via `openstack network agent list`:
only OVN agents present, no OVS agents. No migration needed.

### D.4: Pacemaker Instance HA check ✅ N/A

Infrared adoption scenario does not configure Instance HA. Pacemaker manages controller
services (Galera, RabbitMQ, HAProxy) but NOT compute resources. Stonith fencing is stopped
(controllers have no route to management 172.16.0.0/24 — expected, cluster still has quorum).

```bash
# Confirm on a controller (via undercloud jump):
ssh -J stack@172.16.0.27 tripleo-admin@192.168.24.6 "sudo pcs status | grep compute"
# Expected: no compute resources
```

### D.5: Adoption prereq OCP objects

> **Routing note:** No static routes are needed on OCP masters. The default gateway
> is m37-09 (192.168.111.1 on the `ocpbm` bridge). m37-09 has the management bridge
> at 172.16.0.1/24 and routes packets to undercloud-0 (172.16.0.27) automatically.
> OCP pods that need SSH reach undercloud-0 via the default route — no explicit route
> needed. NAD-attached pods (db-migrate) use macvlan on the internalapi VLAN directly.

#### SSH key Secret (`undercloud-ssh-key`)

The adoption Jobs use the infrared-generated key. Infrared places the same SSH key on the
undercloud and all overcloud nodes during provisioning — it is at `/root/.ssh/id_rsa` on
m37-09.

Secret key name must be `identity` (matches what cert-import and ovn-copy jobs expect at
`/mnt/ssh/identity` and `/ssh/identity` respectively).

```bash
# From controller-0 — fetch the key from the hypervisor and create the Secret
scp root@rhos-m37-09.rhosp.eng.rdu2.dc.redhat.com:/root/.ssh/id_rsa /tmp/undercloud-key
oc create secret generic undercloud-ssh-key \
  --from-file=identity=/tmp/undercloud-key \
  -n openstack
rm -f /tmp/undercloud-key

# Verify SSH access via the key (undercloud-0, then ProxyJump to controller-0):
ssh -i /tmp/undercloud-key tripleo-admin@172.16.0.27 "hostname"
ssh -i /tmp/undercloud-key -J tripleo-admin@172.16.0.27 tripleo-admin@192.168.24.6 "hostname"
# Expected: undercloud-0 / controller-0.localdomain (or similar)
```

#### `adopt-params` ConfigMap

Must be created before segment-a (cert-import PreSync reads it). The `source_mariadb_ip`
and `source_db_root_pw` keys are needed before segment-b (db-migrate PreSync).

> **Note:** `adoption_vars.yaml` is a ci-framework artifact (`generate_adoption_vars.yml`).
> Infrared does not generate it. Run the script below from any host with SSH access to
> `stack@undercloud-0`. It runs entirely on the undercloud; SSH to controller nodes uses the
> stack user's built-in SSH config (`ssh controller-0.ctlplane` works without an explicit key).

```bash
# ── Run from your workstation or any bastion with SSH access to the undercloud ──
# Adjust UNDERCLOUD_HOST and UC_SSH_KEY to match the env.
UNDERCLOUD_HOST="172.16.0.27"   # or the hostname/IP of undercloud-0 in your env
UC_SSH_KEY="~/.ssh/id_rsa"      # key that grants stack@ access; adjust per env

ssh -i "${UC_SSH_KEY}" -o StrictHostKeyChecking=no stack@"${UNDERCLOUD_HOST}" bash -s << 'HEREDOC'
set -euo pipefail
echo "=== Generating adoption_vars.yaml on $(hostname -s) ==="

# ── 1. Internalapi VIP (MariaDB endpoint) ─────────────────────────────────────
# /etc/hosts contains the internalapi VIP written by tripleo during deployment.
MARIADB_IP=$(grep 'overcloud\.internalapi\.' /etc/hosts \
  | awk '/^[0-9]/ && !/controller|compute/ {print $1; exit}')
# Fallback: pick the first internalapi entry that looks like a VIP (not a node)
[ -z "${MARIADB_IP}" ] && \
  MARIADB_IP=$(grep 'internalapi' /etc/hosts | awk '{print $1}' | sort -u \
    | python3 -c "
import sys
# The VIP is the IP that doesn't match any .controller-N or .compute-N entry
ips = [l.strip() for l in sys.stdin if l.strip()]
print(ips[0] if ips else '')")
echo "internalapi VIP: ${MARIADB_IP}"

# ── 2. MariaDB root password from hiera on controller-0 ───────────────────────
# stack@undercloud can reach controller nodes directly:
#   ssh controller-0.ctlplane   (hostname from /etc/hosts; key in stack's SSH config)
CTRL_HOSTNAME=$(grep 'controller-0\.ctlplane\b' /etc/hosts | awk '{print $3; exit}')
CTRL_HOSTNAME="${CTRL_HOSTNAME:-controller-0.ctlplane}"
echo "Fetching MariaDB root password from ${CTRL_HOSTNAME}..."
# -n: don't read from stdin (avoids consuming the heredoc pipe)
MARIADB_PW=$(ssh -n -o StrictHostKeyChecking=no -o BatchMode=yes -o ConnectTimeout=15 \
  "${CTRL_HOSTNAME}" \
  "sudo timeout 15 hiera -c /etc/puppet/hiera.yaml mysql::server::root_password 2>/dev/null")
[ -n "${MARIADB_PW}" ] || { echo "ERROR: could not fetch MariaDB root password"; exit 1; }
echo "MariaDB PW: obtained (${#MARIADB_PW} chars)"

# ── 3. Compute node ctlplane IPs from /etc/hosts ─────────────────────────────
# /etc/hosts has entries like: 192.168.24.29 compute-0.ctlplane.redhat.local compute-0.ctlplane
COMPUTE_IPS=$(grep '\.ctlplane\..*compute' /etc/hosts \
  | awk '{print $1}' | sort -u | tr '\n' ' ' | sed 's/ $//')
[ -n "${COMPUTE_IPS}" ] || \
  COMPUTE_IPS=$(grep 'compute.*ctlplane' /etc/hosts \
    | awk '{print $1}' | sort -u | tr '\n' ' ' | sed 's/ $//')
echo "Compute ctlplane IPs: ${COMPUTE_IPS}"

# ── 4. Controller node ctlplane IPs from /etc/hosts ──────────────────────────
CONTROLLER_IPS=$(grep '\.ctlplane\..*controller' /etc/hosts \
  | awk '{print $1}' | sort -u | tr '\n' ' ' | sed 's/ $//')
echo "Controller ctlplane IPs: ${CONTROLLER_IPS}"

# ── 5. Per-compute network IPs (internalapi / storage / tenant) from /etc/hosts
# Used by phase4-nodeset-compute.yaml fixedIP entries.
COMPUTE_NETWORK_IPS=$(python3 -c "
import re, sys

with open('/etc/hosts') as f:
    lines = f.readlines()

nodes = {}
for line in lines:
    line = line.strip()
    if not line or line.startswith('#'):
        continue
    parts = line.split()
    ip = parts[0]
    for name in parts[1:]:
        m = re.match(r'(compute-\d+)\.(internalapi|storage|tenant|ctlplane)', name)
        if m:
            node, net = m.group(1), m.group(2)
            nodes.setdefault(node, {})[net] = ip

for node in sorted(nodes):
    nets = nodes[node]
    print(f\"{node}: ctlplane={nets.get('ctlplane','')} internalapi={nets.get('internalapi','')} storage={nets.get('storage','')} tenant={nets.get('tenant','')}\")
")
echo "Per-compute IPs:"
echo "${COMPUTE_NETWORK_IPS}"

# ── 6. Write adoption_vars.yaml ───────────────────────────────────────────────
# Prefix each line of COMPUTE_NETWORK_IPS with "# " so they remain valid YAML comments
COMPUTE_COMMENT=$(echo "${COMPUTE_NETWORK_IPS}" | sed 's/^/# /')

UC_HOST=$(hostname -I | awk '{print $1}')
cat > ~/adoption_vars.yaml << EOF
# adoption_vars.yaml — generated $(date -Iseconds) on $(hostname -s)
# Equivalent to what ci-framework generate_adoption_vars.yml produces.
# Edit and re-run if values change.
---
undercloud_host: "${UC_HOST}"
undercloud_user: "tripleo-admin"

source_mariadb_ip: "${MARIADB_IP}"
source_db_root_pw: "${MARIADB_PW}"

# Space-separated ctlplane IPs — used by nncp-derive job (segment-c).
# Optional: if absent, the job queries the undercloud directly.
compute_node_ips: "${COMPUTE_IPS}"
controller_node_ips: "${CONTROLLER_IPS}"

internalapi_vip: "${MARIADB_IP}"

# Per-compute network IPs (reference; for populating phase4-nodeset-compute.yaml)
${COMPUTE_COMMENT}
EOF

echo ""
echo "=== ~/adoption_vars.yaml written (password masked below) ==="
grep -v "root_pw" ~/adoption_vars.yaml
HEREDOC
```

Example output on m37-09 (password masked):

```yaml
# adoption_vars.yaml — generated 2026-12-24T14:47:32+00:00 on undercloud-0
---
undercloud_host: "172.16.0.27"
undercloud_user: "tripleo-admin"

source_mariadb_ip: "172.17.1.52"
source_db_root_pw: "<masked>"

compute_node_ips: "192.168.24.29 192.168.24.36"
controller_node_ips: "192.168.24.34 192.168.24.40 192.168.24.6"

internalapi_vip: "172.17.1.52"

# Per-compute network IPs (reference for phase4-nodeset-compute.yaml fixedIP):
# compute-0: ctlplane=192.168.24.29 internalapi=172.17.1.10 storage=172.17.3.36 tenant=172.17.2.95
# compute-1: ctlplane=192.168.24.36 internalapi=172.17.1.26 storage=172.17.3.11 tenant=172.17.2.93
```

```bash
# ── After generating adoption_vars.yaml, create the OCP ConfigMap ──────────
# (Run from cifmw-controller-0 as zuul; KUBECONFIG=/home/zuul/.kube/config)
MARIADB_IP=$(ssh tripleo-admin@172.16.0.27 "grep source_mariadb_ip ~/adoption_vars.yaml | awk '{print \$2}' | tr -d '\"'")
MARIADB_PW=$(ssh tripleo-admin@172.16.0.27 "grep source_db_root_pw ~/adoption_vars.yaml | awk '{print \$2}' | tr -d '\"'")

oc create configmap adopt-params \
  --from-literal=undercloud_host=172.16.0.27 \
  --from-literal=undercloud_user=tripleo-admin \
  --from-literal=source_mariadb_ip="${MARIADB_IP}" \
  --from-literal=source_db_root_pw="${MARIADB_PW}" \
  -n openstack
```

> **Keys used by Jobs:**
> - `cert-import` (segment-a): `undercloud_host`, `undercloud_user`
> - `ovn-copy` (segment-b): `undercloud_host`, `undercloud_user`
> - `db-migrate` (segment-b): `source_mariadb_ip`, `source_db_root_pw`
> - `nncp-derive` (segment-c): `undercloud_host`, `undercloud_user`, `compute_node_ips` (optional — job queries undercloud if absent)

### D.6: TLS-e certificate backup ✅ N/A

Infrared deployed with `--overcloud-ssl no` (TLS-e not enabled). No certificates to back up.

> **Note:** The Segment A `cert-import` PreSync Job is already adapted for non-TLS-e:
> it auto-detects FreeIPA by checking `test -f /etc/ipa/ca.crt` on the undercloud.
> If absent, it skips the CA cert/key steps and the `rootca-internal`/`combined-ca-bundle`
> Secrets — only the `keystone` Secret (fernet + credential keys) is always written.

---

## Part D.7: OSP 17.1 → RHOSO adoption parameters reference

After OSP 17.1 is fully deployed, the `deploy-osp-adoption.yml` playbook writes
`~/adoption_vars.yaml` on `controller-0` (via `generate_adoption_vars.yml` and
`adoption_vars.yaml.j2`). This file covers most of what the adoption segments need.

### Parameters produced by `adoption_vars.yaml` (auto-generated)

| Parameter | Description | Used by |
|---|---|---|
| `source_mariadb_ip` | controller-1 internalapi IP | Seg B db-migrate Job |
| `source_ovndb_ip` | controller-1 internalapi IP | OVN config |
| `source_galera_members` | all controllers → internalapi IP map | Seg B db-migrate pre-flight |
| `edpm_nodes` | per-compute: hostname, ansibleHost (ctlplane IP), `fixedIP` on all 4 networks (ctlplane, internalapi, storage, tenant) | Seg C NodeSet |
| `edpm_nodes_networker` | same structure for networkers + controllers | Seg C NodeSet |
| `upstream_dns` | ctlplane DNS IP | EDPM dns config |
| `standalone_ip` | undercloud IP | SSH reachability |
| `os_cloud_name` | stack name (`overcloud`) | openstack client config |

> Read the generated file from controller-0 before running segments:
> ```bash
> cat ~/adoption_vars.yaml
> ```

### Parameters NOT in `adoption_vars.yaml` — must be derived manually

> **TODO:** Derive these values from the live OSP 17.1 computes before running Segment C.
> Long-term fix: MR !103 items 4/5/6 — a PreSync Job that SSHes to each compute (via
> undercloud proxy jump) and auto-generates the NNCP CRs from `tripleo_config.yaml` +
> `ovs-vsctl` output.

These are needed for Segment C NNCP and NodeSet configs. They are the gaps
covered by MR !103 items 4/5/6 (auto-derive NNCP PreSync Job):

| Parameter | Description | How to get it |
|---|---|---|
| NIC names (bond members, VLAN sub-interfaces) | Used in `phase4-nncp.yaml` per node | SSH to each compute: `sudo cat /etc/os-net-config/tripleo_config.yaml` |
| OVS bridge mapping names (`br-ex` etc.) | `edpm_ovn_bridge_mappings` in NodeSet | SSH to each compute: `sudo ovs-vsctl list Open . \| grep ovn-bridge-mappings` |
| OVN encap IP per compute (internalapi) | Should match the `fixedIP` in `edpm_nodes` | Verify: `sudo ovs-vsctl get Open . external_ids \| grep ovn-encap-ip` |

> **Note:** MAC addresses are NOT needed. Adoption preserves existing IPs via
> `fixedIP` — the NICs keep their existing MACs unchanged.

---

## Part E: Segment A/B/C Execution (manual)

**All syncs are manual.** Auto-sync is OFF on all adoption segment apps.

**Run all commands from `cifmw-controller-0` bastion** (OCP admin node — has `oc` and `argocd`).

> **OSP 17.1 SSH access from controller-0:**
> ```bash
> ssh -J stack@172.16.0.27 tripleo-admin@192.168.24.<N>
> ```
> Undercloud is jump host; SSH user is `tripleo-admin`, not `heat-admin`.

---

### E.0: Register the adoption ArgoCD Applications

> **VP principle — changes via git commits:**
> Per the VP framework design (see `git-ops-documentation/content/env-bootstrap/validated-patterns.md`),
> all changes to ArgoCD-managed resources must come through git commits to the repo that
> ArgoCD syncs against. You commit → push to your fork → ArgoCD reconciles.
> Direct `oc apply` / `oc patch` on ArgoCD-owned objects is a valid shortcut for
> **dev/first-time testing only** and is what we use here. In production CI, the
> Application CRs are rendered by the VP Helm chart and registered via the
> `deploy-argocd-app.yaml` playbook — never patched directly.

The three adoption segment apps (`openstack-adopt-sega/segb/segc`) do not exist on the
cluster yet — they are created either via the VP Helm override file or via direct
`oc apply`. For this manual dev run, create them directly.

**Repo target — use the personal fork, not the upstream:**
The branch `feat/adoption-segment-a` exists on both `pkomarov/examples` (personal fork,
`origin`) and `rhos-gitops/examples` (upstream). For a manual dev run, point ArgoCD at
the **fork** (`pkomarov/examples`) — that is where active commits go and where fixes are
pushed between syncs. The upstream repo receives commits only after MR !103 merges.

ArgoCD on this cluster already has the Red Hat internal CA injected (required for
`gitlab.cee.redhat.com` HTTPS clones — done as part of the VP bootstrap). No extra
repository credentials are needed if the fork is public on gitlab.cee.

Each app has `syncPolicy: {}` (auto-sync OFF). ArgoCD registers it as `OutOfSync` but
does nothing until you explicitly call `argocd app sync`.

```bash
# From controller-0 — create all three adoption segment Application CRs
# REPO points at the personal fork (pkomarov/examples), NOT rhos-gitops/examples,
# because feat/adoption-segment-a is actively developed there.
# Change to rhos-gitops/examples only after MR !103 merges to main.

ARGOCD_NS="vp-gitops"
REPO="https://gitlab.cee.redhat.com/pkomarov/examples.git"
BRANCH="feat/adoption-segment-a"
BASE_PATH="environments/cifmw-demo/adoption"

for seg in a b c; do
  oc apply -n ${ARGOCD_NS} -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: openstack-adopt-seg${seg}
  namespace: ${ARGOCD_NS}
spec:
  project: default
  source:
    repoURL: ${REPO}
    targetRevision: ${BRANCH}
    path: ${BASE_PATH}/segment-${seg}
  destination:
    server: https://kubernetes.default.svc
    namespace: openstack
  syncPolicy: {}
EOF
  echo "Created openstack-adopt-seg${seg}"
done

# Verify all three apps are registered (OutOfSync is expected — auto-sync is OFF)
argocd app list | grep adopt
```

Expected output: three apps listed as `OutOfSync / Healthy` (or `OutOfSync / Missing`
before the first sync).

> **To update the code between syncs (VP principle in practice):**
> Push a new commit to `feat/adoption-segment-a` on `pkomarov/examples`, then
> `argocd app sync openstack-adopt-seg<X>`. ArgoCD will pull the new commit.
> Never edit YAML files and `oc apply` them directly — ArgoCD will immediately
> revert them to the git state on the next sync.

---

### E.1: ArgoCD login (once per session)

```bash
PASS=$(oc get secret vp-gitops-cluster -n vp-gitops -o jsonpath='{.data.admin\.password}' | base64 -d)
HOST=$(oc -n vp-gitops get routes -o jsonpath='{.items[0].spec.host}')
argocd login --username admin --password ${PASS} ${HOST} --skip-test-tls --insecure
argocd app list
```

---

### E.2: Segment A — TLS-e certs + back-end OSCP (~15 min)

**OSP 17.1 state going in:** overcloud fully up, all services running, undercloud
reachable at `172.16.0.27`. 17.1 must stay up throughout Segment A — the cert-import
Job SSHes to the live undercloud.

#### What Segment A applies (wave order)

| Wave | Resource | What it does |
|---|---|---|
| PreSync -2 | SA + Role + RoleBinding (`cert-import`) | Grants the cert-import pod permission to read `undercloud-ssh-key` and write 3 Secrets |
| PreSync -1 | Job `cert-import` | SSHes to undercloud; fetches fernet/credential keys; conditionally fetches CA cert+key (TLS-e only); writes `keystone`, `rootca-internal`, `combined-ca-bundle` Secrets |
| Sync w15 | Issuer `rootca-internal` | cert-manager Issuer referencing the Secret written at PreSync; must have all 4 `osp-rootca-issuer-*` labels |
| Sync w20 | `OpenStackControlPlane` | Back-end services only: DNS, Memcached, 2× Galera, 2× RabbitMQ. OVN `enabled: false`. All API services `enabled: false`. `Prune=false` annotation. |

#### E.2.1: Verify prerequisites

```bash
# adopt-params ConfigMap exists with all required keys
oc get configmap adopt-params -n openstack -o yaml | grep -E "undercloud_host|undercloud_user|source_mariadb|source_db_root"

# undercloud-ssh-key Secret exists with key name 'identity'
oc get secret undercloud-ssh-key -n openstack -o jsonpath='{.data}' | python3 -m json.tool | grep identity

# cert-manager is running (required for wave 15 Issuer)
oc get pods -n cert-manager | grep Running

# openstack namespace exists
oc get namespace openstack
```

#### E.2.2: Trigger Segment A

```bash
argocd app sync openstack-adopt-sega --server-side --prune
```

ArgoCD immediately runs the PreSync phase before applying any Sync-phase resources.

#### E.2.3: Monitor PreSync — cert-import RBAC (wave -2)

Applied first, before the Job pod starts. Confirm the RBAC objects exist:

```bash
oc get serviceaccount cert-import -n openstack
oc get role cert-import -n openstack
oc get rolebinding cert-import -n openstack
```

#### E.2.4: Monitor PreSync — cert-import Job (wave -1)

This Job runs a `ubi9/ose-cli` pod that installs `openssh-clients + jq`, SSHes to the
undercloud, fetches keystone keys (and optionally CA certs), then calls
`oc apply --server-side --force-conflicts` to write the Secrets.

```bash
# Watch the Job appear and complete (backoffLimit: 0 — single attempt)
oc get job cert-import -n openstack -w

# Stream logs (pod name changes per sync — query by job label)
oc logs -f -n openstack -l job-name=cert-import

# Check exit status
oc get job cert-import -n openstack -o jsonpath='{.status}'
# Expected: {"completionTime":"...", "succeeded":1}
```

**What to look for in logs:**
```
=== Phase 1: cert + keystone key import ===
Undercloud: tripleo-admin@172.16.0.27
--- Checking for TLS-e (FreeIPA CA) ---
TLS-e not detected (/etc/ipa/ca.crt absent) — skipping CA cert/key
--- Fetching Keystone fernet keys ---
--- Fetching Keystone credential keys ---
--- Writing keystone (fernet + credential keys) ---
=== cert-import complete (TLS-e: false) ===
```

**If the Job fails:**
```bash
oc describe job cert-import -n openstack   # see failure reason
oc logs -n openstack -l job-name=cert-import --previous   # last attempt logs
```

**After Job exits 0 — verify Secrets written:**
```bash
# keystone Secret must exist with FernetKeys0/1 and CredentialKeys0/1
oc get secret keystone -n openstack -o jsonpath='{.data}' | python3 -m json.tool
# Expected: FernetKeys0, FernetKeys1, CredentialKeys0, CredentialKeys1 keys

# TLS-e not deployed on this env — rootca-internal is NOT written (expected)
oc get secret rootca-internal -n openstack 2>&1
# Expected: "not found" — OK because infrared was deployed with --overcloud-ssl no
```

> **Note — no rootca-internal Secret:** Because this env has no TLS-e (infrared deployed
> with `--overcloud-ssl no`), the cert-import Job skips the CA cert/key steps.
> The `rootca-internal` Secret will not exist. Wave 15 Issuer references it, so the
> Issuer will be `NotReady` until a self-signed CA is substituted — see the note below.

#### E.2.5: Monitor Sync wave 15 — Issuer `rootca-internal`

```bash
oc get issuer rootca-internal -n openstack
# If TLS-e cert was written: Ready = True
# If no TLS-e (this env): Ready = False — cert-manager can't find the Secret

# Check conditions
oc describe issuer rootca-internal -n openstack | grep -A5 Conditions
```

> **Action required for non-TLS-e env:** If the Issuer is `NotReady` because
> `rootca-internal` Secret doesn't exist, create a self-signed CA Secret manually:
> ```bash
> # Generate a self-signed CA cert and key
> openssl req -x509 -newkey rsa:4096 -keyout /tmp/ca.key -out /tmp/ca.crt \
>   -days 3650 -nodes -subj "/CN=RHOSO-adoption-CA"
>
> oc create secret tls rootca-internal \
>   --cert=/tmp/ca.crt --key=/tmp/ca.key \
>   -n openstack
> rm -f /tmp/ca.key /tmp/ca.crt
> # Issuer should become Ready within ~10s
> ```

#### E.2.6: Monitor Sync wave 20 — OpenStackControlPlane back-ends

ArgoCD applies the OSCP CR after wave 15 Issuer is Healthy. The openstack-operator
reconciles it and deploys: DNS, Memcached, 2× Galera clusters, 2× RabbitMQ.

```bash
# Watch overall OSCP condition
oc get openstackcontrolplane openstack -n openstack -w
# Target: Ready=True  (can take 10-15 min for all StatefulSets to come up)

# Detailed status per service
oc get openstackcontrolplane openstack -n openstack \
  -o jsonpath='{.status.conditions}' | python3 -m json.tool | \
  grep -E '"type"|"status"|"message"'

# Check individual pods coming up
oc get pods -n openstack | grep -E 'galera|rabbitmq|memcached|dnsmasq'
```

**Expected pods when Segment A is complete:**
```
openstack-galera-0          Running    (default cell MariaDB)
openstack-cell1-galera-0    Running    (cell1 MariaDB)
rabbitmq-server-0           Running    (default RabbitMQ)
rabbitmq-cell1-server-0     Running    (cell1 RabbitMQ)
memcached-0                 Running
dnsmasq-...                 Running
```

**Verify API services are NOT running (expected at Seg A end):**
```bash
oc get pods -n openstack | grep -E 'keystone|nova|neutron|glance|cinder'
# Expected: none
```

#### E.2.7: Confirm Segment A healthy

> **Expected end-state note:** ArgoCD shows `Health Status: Progressing` (not Healthy) at Seg A end.
> `OpenStackControlPlaneClientReady: Unknown` and `Ready: Unknown` are **expected and not a fault**.
> The openstackclient needs the `openstack-config` ConfigMap which Keystone creates; Keystone is
> intentionally disabled in Seg A. Both conditions resolve automatically when Seg B enables Keystone.
>
> Use the backend service conditions below to confirm Seg A is complete — do NOT wait for `Ready: True`.

```bash
# Check 1 — ArgoCD sync status (Synced is expected; Progressing health is expected)
argocd app get openstack-adopt-sega --grpc-web
# Expected: Sync Status: Synced
# Expected: Health Status: Progressing  ← normal for Seg A (not Healthy until Seg B)

# Check 2 — Backend service health (all four must be True to proceed)
oc get openstackcontrolplane openstack -n openstack -o json | python3 -c "
import json,sys
cs=json.load(sys.stdin)['status']['conditions']
wanted={
  'OpenStackControlPlaneDNSReadyCondition': 'DNS',
  'OpenStackControlPlaneMariaDBReady':      'Galera (openstack + openstack-cell1)',
  'OpenStackControlPlaneMemcachedReady':    'Memcached',
  'OpenStackControlPlaneRabbitMQReady':     'RabbitMQ (rabbitmq + rabbitmq-cell1)',
}
all_ok=True
for c in cs:
    t=c['type']
    if t in wanted:
        ok = c['status'] == 'True'
        print(('[OK]  ' if ok else '[FAIL]'), wanted[t])
        if not ok: all_ok=False
print()
print('Result: All healthy - proceed to Phase 2b.' if all_ok else 'FAIL: check above.')
print()
print('NOTE: Ready=Unknown + ClientReady=Unknown are expected in Seg A (Keystone disabled).')
"
# Expected output:
#   [OK]   DNS
#   [OK]   Galera (openstack + openstack-cell1)
#   [OK]   Memcached
#   [OK]   RabbitMQ (rabbitmq + rabbitmq-cell1)
#   Result: All healthy - proceed to Phase 2b.

# Check 3 — Pods running
oc get pods -n openstack | grep -E 'galera|rabbitmq|memcached|dnsmasq'
# Expected: 6 pods Running:
#   dnsmasq-dns-*          Running
#   memcached-0            Running
#   openstack-galera-0     Running
#   openstack-cell1-galera-0  Running
#   rabbitmq-server-0      Running
#   rabbitmq-cell1-server-0  Running
```

> **Condition name quirk:** The Galera condition is `OpenStackControlPlaneMariaDBReady` (kept the
> old name from before the `mariadb` → `galera` CRD rename in openstack-operator v1.24.0).

---

### MANUAL GATE — Phase 2b: Stop OSP 17.1 services (downtime begins)

**Do this BEFORE triggering Segment B.**
This is the moment downtime begins. 17.1 services stop; RHOSO 18 API services are not
yet running. The gap closes when Segment B wave 10 finishes (~21 min from trigger).

```bash
# On ALL 3 OSP 17.1 controllers — stop Pacemaker cluster
# (Pacemaker controls all OpenStack services: Galera, RabbitMQ, HAProxy, nova-api, etc.)
for ctrl_ip in 192.168.24.6 192.168.24.40 192.168.24.34; do
  echo "=== Stopping Pacemaker on ${ctrl_ip} ==="
  ssh -J tripleo-admin@172.16.0.27 tripleo-admin@${ctrl_ip} \
    "sudo pcs cluster stop --force"
done

# Verify all controllers stopped
for ctrl_ip in 192.168.24.6 192.168.24.40 192.168.24.34; do
  echo "=== ${ctrl_ip} ==="
  ssh -J tripleo-admin@172.16.0.27 tripleo-admin@${ctrl_ip} \
    "sudo pcs status | grep -E 'cluster status|OFFLINE|Stopped'"
done

# Verify 17.1 Galera VIP (172.17.1.52) is still reachable from OCP
# (Galera must remain up for db-migrate to dump the DBs)
# Check from a debug pod:
oc run -it --rm galera-check --image=registry.access.redhat.com/ubi9/ubi \
  --restart=Never -- bash -c \
  "mysql -h 172.17.1.52 -u root --connect-timeout=5 -e 'SHOW DATABASES;' 2>&1 | head -5"
```

> **Note:** `pcs cluster stop` stops all OpenStack services managed by Pacemaker
> (Galera, RabbitMQ, HAProxy, all nova-api/neutron-server, etc.) but leaves the host OS
> and Galera cluster files intact. The db-migrate Job connects directly to the Galera VIP
> (172.17.1.52) which is still routable via the internalapi VLAN until the Job finishes.

---

### E.3: Segment B — DB migration + OVN migration + full control plane (~35 min)

#### What Segment B applies (wave order)

| Wave | Resource | What it does |
|---|---|---|
| PreSync -2 | SA + Role + RoleBinding (`db-migrate`) | Grants the db-migrate pod permission to exec into Galera, manage PVCs, create Pods |
| PreSync -1 | Job `db-migrate` (~10 min) | Connects to 17.1 Galera VIP (172.17.1.52); dumps every DB; restores into the RHOSO Galera clusters with renames (`ovs_neutron→neutron`, `nova→nova_cell1`); routes cell1 DBs to `openstack-cell1-galera-0` |
| PreSync 0 | Job `ovn-copy` (~5 min) | SSHes to 17.1 controller-0; runs `ovsdb-tool cluster-to-standalone` on NB+SB Raft DB files; creates OVN PVCs with exact StatefulSet names; copies DB files into PVCs via helper pod |
| Sync w10 | `OpenStackControlPlane` (full) | Patches the OSCP CR: enables OVN DB clusters (NB+SB, picks up pre-populated PVCs); enables all API services in adoption order (keystone → barbican → neutron → glance → cinder → placement → nova → heat → ...) |

#### E.3.1: Trigger Segment B

```bash
argocd app sync openstack-adopt-segb --server-side --prune
```

#### E.3.2: Monitor PreSync — db-migrate Job (wave -1, ~10 min)

The db-migrate Job connects to `172.17.1.52` (the 17.1 Galera VIP) over the
`internalapi-static` NAD attached to the Job pod. This requires the VIP to still be
reachable from OCP even though Pacemaker is stopped — confirm before triggering.

```bash
# Watch Job status
oc get job db-migrate -n openstack -w

# Stream logs — the Job prints each DB dump/restore with status
oc logs -f -n openstack -l job-name=db-migrate
```

**What to look for in logs (abbreviated):**
```
=== Phase 2c: DB migration ===
Connecting to source MariaDB at 172.17.1.52...
Dumping keystone... restoring into openstack-galera-0... OK
Dumping nova... renaming to nova_cell1, restoring into openstack-cell1-galera-0... OK
Dumping nova_api... restoring into openstack-galera-0... OK
...
Nova cell cleanup: DELETE FROM nova_cell*/services WHERE binary != 'nova-compute'
UPDATE nova_api.cell_mappings SET name='cell1' WHERE name='default'
=== db-migrate complete ===
```

**Verify after Job completion:**
```bash
oc get job db-migrate -n openstack -o jsonpath='{.status.succeeded}'
# Expected: 1

# Check DB contents arrived (from a galera exec)
oc exec -n openstack openstack-galera-0 -- \
  mysql -u root -e "SHOW DATABASES;" 2>/dev/null
# Expected: keystone, nova_api, nova_cell0, glance, cinder, neutron, heat, designate, ...
```

#### E.3.3: Monitor PreSync — ovn-copy Job (wave 0, ~5 min)

Runs after db-migrate exits 0. SSHes to 17.1 controller-0 (via undercloud ProxyJump),
converts OVN Raft DB files to standalone format, copies into OCP PVCs.

```bash
oc get job ovn-copy -n openstack -w

oc logs -f -n openstack -l job-name=ovn-copy
```

**What to look for:**
```
=== Phase 2c: OVN DB migration ===
--- Converting OVN NB/SB DBs on 17.1 controller-0 ---
OK
NB DB size: XXXXX bytes
SB DB size: XXXXX bytes
PVC ovndbcluster-nb-etc-ovn-ovsdbserver-nb-0 already exists / created
PVC ovndbcluster-sb-etc-ovn-ovsdbserver-sb-0 created
Waiting for helper pod to become Ready...
DB files copied into PVCs:
...
=== ovn-copy complete ===
```

**Verify PVCs exist:**
```bash
oc get pvc -n openstack | grep ovndbcluster
# Expected:
# ovndbcluster-nb-etc-ovn-ovsdbserver-nb-0   Bound   10Gi
# ovndbcluster-sb-etc-ovn-ovsdbserver-sb-0   Bound   10Gi
```

#### E.3.4: Monitor Sync wave 10 — full OpenStackControlPlane (~21 min)

After both PreSync Jobs exit 0, ArgoCD applies the full OSCP overlay. The
openstack-operator reconciles the existing OSCP CR (from Segment A) with the new
configuration that enables OVN and all API services.

```bash
# Watch OSCP overall Ready condition
oc get openstackcontrolplane openstack -n openstack -w

# See individual service status
oc get openstackcontrolplane openstack -n openstack \
  -o jsonpath='{.status.conditions}' | python3 -m json.tool | \
  grep -E '"type"|"status"'

# Watch OVN DB pods start (they load data from the PVCs written by ovn-copy)
oc get pods -n openstack | grep -E 'ovndbcluster|ovnnorthd'

# Watch API service pods appear in adoption order
oc get pods -n openstack -w | grep -E 'keystone|neutron|nova|glance|cinder'
```

**Verify endpoints present (control-plane adoption complete):**
```bash
# openstack client must be pre-deployed or run from the openstackclient pod
oc exec -n openstack deploy/openstackclient -- \
  openstack endpoint list --interface internal | head -20
# Expected: keystone, nova, neutron, glance, cinder endpoints present
```

#### E.3.5: Confirm Segment B healthy

```bash
argocd app get openstack-adopt-segb
# Expected: Synced / Healthy

oc get openstackcontrolplane openstack -n openstack \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
# Expected: True
```

---

### MANUAL GATE — Phase 4-pre: Stop 17.1 nova-compute ⚠ POINT OF NO RETURN

**Do this BEFORE triggering Segment C.**
Once nova-compute is stopped on 17.1 computes, existing VM instances become
unschedulable on the old cloud. There is no rollback from this point.

```bash
# Stop nova-compute on all OSP 17.1 compute nodes
for compute_ip in 192.168.24.29 192.168.24.36; do
  echo "=== Stopping nova-compute on ${compute_ip} ==="
  ssh -J tripleo-admin@172.16.0.27 tripleo-admin@${compute_ip} \
    "sudo systemctl stop openstack-nova-compute"
done

# Verify nova-compute stopped on each node
for compute_ip in 192.168.24.29 192.168.24.36; do
  ssh -J tripleo-admin@172.16.0.27 tripleo-admin@${compute_ip} \
    "systemctl is-active openstack-nova-compute || echo STOPPED"
done
# Expected: STOPPED / inactive on each compute

# Confirm nova sees no running computes in 17.1 side
# (RHOSO nova will discover them in Segment C PostSync)
oc exec -n openstack deploy/openstackclient -- \
  openstack compute service list --service nova-compute
# Expected: empty or only the new RHOSO computes (none yet)
```

---

### E.4: Segment C — Data plane + compute adoption (~90 min)

#### What Segment C applies (wave order)

| Wave | Resource | What it does |
|---|---|---|
| Sync w-6 | SA + Role + ClusterRole + Bindings (`nncp-derive`) | Grants the nncp-derive pod ClusterRole to get/create NNCPs; namespace Role to read `undercloud-ssh-key`, get/patch NodeSet |
| PreSync -5 | Job `nncp-derive` | SSHes to each compute (via undercloud ProxyJump); reads `/etc/os-net-config/tripleo_config.yaml` + `ovs-vsctl`; applies per-node NNCP CRs; writes `nncp-derived-config` ConfigMap |
| Sync w10 | SA + Role (`adoption-jobs`) | RBAC for PostSync Jobs |
| Sync w10 | `NodeNetworkConfigurationPolicy` (static fallback) | NMState NIC layout for edpm-compute-0 (overridden by nncp-derive per-node NNCPs if that Job succeeded) |
| Sync w10 | ConfigMap `nova-cells-global-config` | Sets `disable_compute_service_check_for_ffu=True` (FFU workaround) |
| Sync w15 | `OpenStackDataPlaneNodeSet` `adopted-compute` | Declares all compute nodes as EDPM-managed (`preProvisioned: true`); 16 adoption services; ArgoCD gates on `SetupReady=True` (not `Ready`) |
| Sync w16 | `DataPlaneDeployment` `pre-adoption-validation` | Runs `osp.edpm.pre_adoption_validation` Ansible across computes; SSH connectivity + service state check; must pass before irreversible adopt starts |
| Sync w17 | Job `nodeset-patch` (Sync hook) | Reads `nncp-derived-config` ConfigMap; patches `adopted-compute` NodeSet with fixedIPs (internalapi/storage/tenant per node) + correct OVS bridge name |
| Sync w18 | `DataPlaneDeployment` `tripleo-cleanup` | Runs `osp.edpm.tripleo_cleanup` Ansible; removes residual TripleO config artifacts before EDPM takes over |
| Sync w20 | `DataPlaneDeployment` `adopt-deployment` (~15-40 min) | Full adoption Ansible run across all computes; configures OVN, neutron-metadata, libvirt, nova-cell1, all 16 EDPM services |
| Sync w30 | `DataPlaneDeployment` `ffu-deployment` (~10 min) | FFU: runs only `nova-cell1` service; upgrades nova-compute package; leaves all other services unchanged |
| Sync w35 | `OpenStackDataPlaneNodeSet` `openstack-networker` | Declares 17.1 controller nodes as OVN GW chassis (`edpm_enable_chassis_gw: true`); ArgoCD gates on `SetupReady=True` |
| Sync w40 | `DataPlaneDeployment` `networker-deployment` (~5 min) | Ansible on networker nodes: configure-network, validate-network, ovn, neutron-metadata only |
| PostSync w0 | Job `ffu-post-steps` | Patches OSCP to set `disable_compute_service_check_for_ffu=false`; waits OSCP `Ready`; runs `nova-manage db online_data_migrations` on cell0+cell1 conductors |
| PostSync w1 | Job `nova-discover-hosts` | `nova-manage cell_v2 discover_hosts --verbose`; maps adopted computes into Nova cells DB |
| PostSync w2 | Job `neutron-agent-cleanup` | Deletes stale `ovn-controller-gateway` Neutron agent DB entries for old 17.1 controllers |
| PostSync w3 | Job `adoption-validate` | 4-check smoke test: endpoint list (hard), server list (soft), ovn-metadata-agent alive (hard), keystone HTTP probe (hard) |

#### E.4.1: Trigger Segment C

```bash
argocd app sync openstack-adopt-segc --server-side --prune
```

#### E.4.2: Monitor PreSync — nncp-derive Job (wave -5)

```bash
oc get job nncp-derive -n openstack -w

oc logs -f -n openstack -l job-name=nncp-derive
```

**What to look for:**
```
=== Deriving config for edpm-compute-0 (192.168.24.29) ===
OK: applied NNCP for edpm-compute-0
=== Deriving config for edpm-compute-1 (192.168.24.36) ===
OK: applied NNCP for edpm-compute-1
=== Writing ConfigMap nncp-derived-config ===
=== nncp-derive complete ===
```

**Verify NNCPs and ConfigMap:**
```bash
# Per-node NNCPs applied to OCP nodes
oc get nncp | grep edpm-compute
# Expected: edpm-compute-0, edpm-compute-1 (Available)

oc get nncp edpm-compute-0 -o jsonpath='{.status.conditions[?(@.type=="Available")].status}'
# Expected: True

# ConfigMap written for wave-17 patch job
oc get configmap nncp-derived-config -n openstack -o jsonpath='{.data.derived\.json}' | python3 -m json.tool
# Expected: {"edpm-compute-0": {"internalapi_ip": "...", "storage_ip": "...", ...}, ...}
```

#### E.4.3: Monitor Sync waves 15-18

```bash
# Wave 15 — NodeSet SetupReady (not Ready — Ansible hasn't run yet)
oc get osdpns adopted-compute -n openstack -w
# Expected: SetupReady=True (usually within ~30s of CR apply)

oc get osdpns adopted-compute -n openstack \
  -o jsonpath='{.status.conditions[?(@.type=="SetupReady")].status}'
# Expected: True

# Wave 16 — pre-adoption-validation DataPlaneDeployment (~2-5 min)
oc get osdpd -n openstack -w
oc logs -n openstack -l osdpd=pre-adoption-validation --tail=20

# Wave 17 — nodeset-patch Sync hook Job
oc get job nodeset-patch -n openstack -w
oc logs -n openstack -l job-name=nodeset-patch
# Expected: "patched adopted-compute with fixedIPs and bridge_mappings"

# Verify fixedIPs were set on the NodeSet
oc get osdpns adopted-compute -n openstack \
  -o jsonpath='{.spec.nodes}' | python3 -m json.tool | grep -A3 fixedIP

# Wave 18 — tripleo-cleanup (~2-5 min)
oc get osdpd tripleo-cleanup -n openstack -w
```

#### E.4.4: Monitor Sync wave 20 — full adoption Ansible (~15-40 min)

This is the main adoption Deployment. Runs all 16 services across all compute nodes.

```bash
oc get osdpd adopt-deployment -n openstack -w
# Expected: eventually Ready=True

# Follow Ansible output from the dataplane-operator ansible runner
oc logs -n openstack -l osdpd=adopt-deployment -f --tail=50

# Or watch the AnsibleEE pods
oc get pods -n openstack | grep ansibleee
```

#### E.4.5: Monitor Sync wave 30 — FFU DataPlaneDeployment (~10 min)

Runs only `nova-cell1` service (nova-compute FFU). Runs after wave 20 `Ready`.

```bash
oc get osdpd ffu-deployment -n openstack -w
oc logs -n openstack -l osdpd=ffu-deployment -f --tail=20
```

#### E.4.6: Monitor Sync waves 35/40 — Networker NodeSet + Deployment (~5 min)

```bash
# Wave 35 — networker NodeSet SetupReady
oc get osdpns openstack-networker -n openstack -w
oc get osdpns openstack-networker -n openstack \
  -o jsonpath='{.status.conditions[?(@.type=="SetupReady")].status}'
# Expected: True

# Wave 40 — networker Ansible (configure-network, validate-network, ovn, neutron-metadata)
oc get osdpd networker-deployment -n openstack -w
oc logs -n openstack -l osdpd=networker-deployment -f --tail=20
```

#### E.4.7: Monitor PostSync Jobs

PostSync Jobs run after all Sync-phase resources (wave 40 Deployment) are Synced+Healthy.

```bash
# PostSync wave 0 — ffu-post-steps
# Patches OSCP (remove FFU workaround) + nova-manage db online_data_migrations
oc get job ffu-post-steps -n openstack -w
oc logs -n openstack -l job-name=ffu-post-steps -f

# PostSync wave 1 — nova-discover-hosts
oc get job nova-discover-hosts -n openstack -w
oc logs -n openstack -l job-name=nova-discover-hosts

# PostSync wave 2 — neutron-agent-cleanup
oc get job neutron-agent-cleanup -n openstack -w
oc logs -n openstack -l job-name=neutron-agent-cleanup

# PostSync wave 3 — adoption-validate (4-check smoke test)
oc get job adoption-validate -n openstack -w
oc logs -n openstack -l job-name=adoption-validate
# Look for: FAILURES=0 and "=== adoption-validate PASSED ==="
```

#### E.4.8: Confirm Segment C healthy

```bash
argocd app get openstack-adopt-segc
# Expected: Synced / Healthy

# adoption-validate passed (FAILURES=0)
oc logs -n openstack -l job-name=adoption-validate | grep -E "FAILURES|PASSED|FAILED"

# Computes visible in RHOSO
oc exec -n openstack deploy/openstackclient -- \
  openstack hypervisor list
# Expected: OSP 17.1 compute nodes listed as hypervisors

# Nova compute services up
oc exec -n openstack deploy/openstackclient -- \
  openstack compute service list --service nova-compute
# Expected: adopted computes listed as Up / enabled

# OVN metadata agent alive on all computes
oc exec -n openstack deploy/openstackclient -- \
  openstack network agent list --agent-type ovn-metadata-agent
# Expected: each compute has an Alive=True ovn-metadata-agent
```

---

### E.5: Post-adoption cleanup (Segment B resync)

After adoption is complete, remove the FFU workaround ConfigMap from the Segment B
OSCP overlay so nova resumes normal version enforcement.

```bash
# 1. In the git branch — remove nova-cells-global-config from segment-b/phase3-controlplane.yaml
#    (delete the ConfigMap reference and set disable_compute_service_check_for_ffu=false)
# 2. Commit + push to feat/adoption-segment-a
# 3. ArgoCD detects the change (OutOfSync) — trigger resync:
argocd app sync openstack-adopt-segb --server-side --prune
# Nova conductor pods restart with normal version enforcement
```

---

## Verification

### After RHOSO 18 cleanup (Part B)

```bash
# No OpenStack CRs remain
oc get openstackcontrolplane,openstackdataplanenodeset,openstackdataplanedeployment -n openstack
# No Galera PVCs
oc get pvc -n openstack
# No greenfield compute VMs
ssh -i ~/.ssh/id_ecdsa_new root@rhos-m37-09.rhosp.eng.rdu2.dc.redhat.com "virsh list --all | grep compute"
```

### After OSP 17.1 deploy (Part C)

```bash
# From undercloud (ssh stack@172.16.0.27)
ssh stack@172.16.0.27 bash -s <<'EOF'
source ~/stackrc
openstack stack list          # CREATE_COMPLETE
openstack server list         # 5 servers ACTIVE (3 ctrl + 2 compute)
source ~/overcloudrc
openstack network agent list  # OVN agents healthy
EOF
```

### After Segment A

```bash
# OSCP healthy (back-ends only)
oc get openstackcontrolplane -n openstack -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
# Expected: True
# Nova/Neutron/Cinder endpoints should NOT yet be ready
```

### After Segment B

```bash
oc get openstackcontrolplane -n openstack -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
# Expected: True (full control plane)
openstack endpoint list        # All endpoints present
```

### After Segment C

```bash
oc get openstackdataplanenodeset -n openstack
openstack hypervisor list      # OSP 17.1 computes visible in RHOSO 18
openstack server list          # Existing VMs migrated over
```

---

## Key risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| ArgoCD re-creates deleted OSCP before adoption | Adoption loop, state corruption | Reconfigure VP override (Part A) **before** deleting CRs |
| RHEL 9.4 image SHA256 unknown | Deployment fails at image validation | Compute SHA256 on m37-09 before Step 1 |
| Disk full on m37-09 `/home` during image download | Step 1 fails partway | Verify ≥450 GB free before running; also check: `df -h /home` |
| `feat/adoption-segment-a` branch stale / rebased | ArgoCD can't sync adoption apps | Confirm branch HEAD and that kustomizations build: run `kustomize build environments/cifmw-demo/adoption/segment-a` before connecting VP to it |
| Phase 0 prereqs missed | Segment A cert-import Job fails | Complete full D.1–D.6 checklist before triggering Segment A |
| Pacemaker not stopped before Segment B | Split-brain: both RHOSO 18 and OSP 17.1 try to serve traffic | Manual gate: verify Pacemaker stopped on all 3 OSP 17.1 controllers |

---

## Progress checklist

> Legend: ✅ done · ⬜ not started · 🔲 blocked (dependency not met)

### Prep / Planning

- ✅ RHOSO 18 redeployed and healthy on m37-09 (pipeline 20545747)
- ✅ MR !112 merged — fixed ArgoCD OutOfSync (`group: ""` ignoreDifferences bug)
- ✅ Execution plan written (`vp_docs/gitops-adoption-execution-plan.md`)
- ✅ OSP 17.1 deploy doc written (`vp_docs/osp17_deploy_cifmw.md`) — supersedes `adoption_osp17_env_setup.md` (deleted; covered laptop-only approach that doesn't work)
- ✅ RHEL 9.4 image URL confirmed
- ✅ MR !103 updated: nncp-derive PreSync Job + nodeset-patch + prevalidate +
  tripleo-cleanup + FFU post-steps; SSH key path / pyyaml / compute_node_ips bugs fixed

### Part A: VP Pattern Reconfiguration (greenfield → adoption)

- ✅ **A.1** Patch Pattern CR — disable `openstack-controlplane` / `openstack-dataplane` apps; add adoption segment apps (`openstack-adopt-sega/segb/segc`) with auto-sync OFF
- ✅ **A.2** `vp-overrides/rhoso-18.yaml` updated: greenfield apps `enabled: false`; adoption segment app entries added pointing at `feat/adoption-segment-a`
- ✅ **A.3** Change applied live via `oc patch pattern rhoso-gitops` — no upstream commit required; adoption segment ArgoCD apps visible and `OutOfSync` with auto-sync OFF

### Part B: RHOSO 18 Preparation

- ✅ **B.1** Verify ArgoCD no longer shows `openstack-controlplane` / `openstack-dataplane` apps (deleted ArgoCD Application CRs directly)
- ✅ **B.2** Delete `OpenStackControlPlane`, `OpenStackDataPlaneDeployment`, `OpenStackDataPlaneNodeSet`
- ✅ **B.3** Delete Galera PVCs (`oc delete pvc -n openstack -l app=galera` — 6 PVCs removed)
- ✅ **B.4** Destroy greenfield compute VMs (`cifmw-compute-zx098j1n-{0,1,2}`) on m37-09 (3 VMs, 9 storage volumes, 3 qcow2 files removed)
- ✅ Verify: ≥135 GB RAM free, ≥450 GB disk free on `/home`, no OpenStack CRs remain (147 GB RAM free, 548 GB disk free, 0 pods/CRs/PVCs in openstack ns)
- ✅ **B.5** Delete remaining orphaned PVCs in `openstack` ns (glance, ovndb x6, rabbitmq x6, prometheus, swift — 15 PVCs removed with `oc delete pvc --all -n openstack`)

### Part C: OSP 17.1 Deployment

- ✅ **C.0** RHEL 9.4 image SHA256 fetched from mirror SHA256SUM file: `650a0aaf2fdf76cca13475748f5d40df2ef5b313b3b153063820c96cbaf40a53`
- ✅ **C.1** Custom files created: `inventory-m37-09.yml`, `m37-09-adoption-vars.yml` (cifmw_architecture_scenario: hci; `cifmw_libvirt_manager_configuration_patch_99_skip_nets: {networks: {}}`), `networking-definition-vars.yml` (pre-fetched from controller-0); `hci.yaml → hci.yml` symlink; `cifmw.general` developer install
- ✅ **C.2** `create-infra.yml` — SKIPPED: VMs already exist from prior reproducer run on m37-09 (undercloud + 3 controllers + 3 computes all running)
- ✅ **C.2** OSP 17.1 deployed via **infrared** (not ci-framework) on 2026-12-23 — all 10 infrared steps complete
  - Approach: infrared virsh+tripleo plugins run directly on m37-09; full procedure in [osp17_deploy_infrared.md](osp17_deploy_infrared.md)
  - Result: 3 controllers (192.168.24.6/.40/.34) + 2 computes; undercloud at 172.16.0.27; SSH user `tripleo-admin`
  - OVN deployed (geneve); Pacemaker HA cluster healthy; `overcloudrc` at `/home/stack/overcloudrc` on undercloud
- ✅ Verify: Heat stack `CREATE_COMPLETE`, 5 servers `ACTIVE`, OVN agents healthy, all services running

### Part D: Phase 0 Manual Prereqs on OSP 17.1

- ✅ **D.1** Verify OSP 17.1 minor version ≥ 17.1.4 — `17.1.20260803` confirmed (well past 17.1.4)
- ✅ **D.2** Verify RHEL version on computes — all nodes (3 controllers + 2 computes) are RHEL 9.2. Official adoption guide §1.2 (p.7) explicitly requires RHEL **9.2** for compute nodes. RHEL 9.4 is only needed for the post-adoption FFU (§5.3), not for adoption itself.
- ✅ **D.3** OVS → OVN check — OVN already deployed (infrared geneve), no migration needed
- ✅ **D.4** Pacemaker Instance HA check — not configured; stonith stopped (expected); cluster healthy
- ✅ **D.5** Create `undercloud-ssh-key` Secret (key: `identity`) + `adopt-params` ConfigMap (all 4 keys) — done 2026-12-24; iptables FORWARD rules added on m37-09 (ocpbm→management); `adoption_vars.yaml` generated on undercloud-0 (`stack` user → `ssh controller-0.ctlplane` for hiera); compute IPs: 192.168.24.29 / 192.168.24.36; source_mariadb_ip: 172.17.1.52
- ✅ **D.6** TLS-e N/A — infrared deployed with `--overcloud-ssl no`; cert-import Job already adapted (skips CA cert/key when FreeIPA absent)

### Part E: Segment A — TLS-e certs + back-end OSCP

- ⬜ **E.1** ArgoCD login from controller-0
- ⬜ **E.2** `argocd app sync openstack-adopt-sega --server-side --prune`
- ⬜ **E.3** Monitor PreSync cert-import Job → verify exit 0
- ⬜ **E.4** Monitor OSCP wave 20 → verify `Ready` (back-ends only: MariaDB, RabbitMQ, Memcached)
- ⬜ Gate: confirm Nova/Neutron API endpoints NOT yet present before proceeding to Seg B

### Part E: Segment B — DB migrate + full control plane ⚠ PARTIAL NO-RETURN

- 🔲 **Gate** Stop OSP 17.1 Pacemaker on all 3 controllers (`pcs cluster stop --all`)
- 🔲 **E.B.1** `argocd app sync openstack-adopt-segb --server-side --prune`
- 🔲 **E.B.2** Monitor db-migrate PreSync Jobs (all Galera members) → all `Completed`
- 🔲 **E.B.3** Monitor ovn-copy PreSync Job → `Completed`
- 🔲 **E.B.4** Monitor full OSCP wave 10 → `Ready`
- 🔲 Verify: all OpenStack endpoints present, control plane healthy

### Part E: Segment C — Data plane + compute adoption ⚠ NO RETURN

- 🔲 **Gate** Stop `openstack-nova-compute` on all OSP 17.1 controllers
- 🔲 **E.C.1** `argocd app sync openstack-adopt-segc --server-side --prune`
- 🔲 **E.C.2** Monitor nncp-derive PreSync Job (wave -5) → NNCPs applied per node
- 🔲 **E.C.3** Verify NNCP `Available` on all compute nodes
- 🔲 **E.C.4** NodeSet wave 15 → pre-validation wave 16 → nodeset-patch wave 17 (fixedIPs set)
- 🔲 **E.C.5** tripleo-cleanup wave 18 → adoption DataPlaneDeployment wave 20 (~15 min)
- 🔲 **E.C.6** FFU DataPlaneDeployment wave 30 (~10 min)
- 🔲 **E.C.7** Networker NodeSet + Deployment waves 35/40 (~5 min)
- 🔲 **E.C.8** PostSync Jobs: ffu-post-steps (w0) → nova-discover-hosts (w1) → neutron-agent-cleanup (w2) → adoption-validate (w3)
- 🔲 Verify: `openstack hypervisor list` shows OSP 17.1 computes in RHOSO 18
