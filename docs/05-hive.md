# 05 — Hive & Hub-and-Spoke

## Definition

**Hive** is an OpenShift operator that manages the **full lifecycle of OpenShift clusters**
(install, upgrade, hibernate, destroy) from a central management cluster (hub).

It follows a **hub-and-spoke** architecture: one hub controls many spoke clusters.

> Hive does NOT manage individual nodes — it manages entire clusters.
> Node management on spoke clusters is done by the spoke's own Machine API (MachineSets).

---

## Hub-and-Spoke Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    HUB CLUSTER                                  │
│  (any OCP/OKD cluster — can be SNO)                            │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Hive Operator (namespace: hive)                          │  │
│  │                                                           │  │
│  │  ClusterDeployment ──► provisions cluster (IPI)           │  │
│  │  ClusterImageSet   ──► OCP/OKD release image              │  │
│  │  SyncSet           ──► push config to spoke               │  │
│  │  SelectorSyncSet   ──► push config to spoke (by label)    │  │
│  │  ClusterPool       ──► pre-provision spare clusters        │  │
│  │  Hibernation       ──► pause/resume clusters              │  │
│  └───────────────────────────────────────────────────────────┘  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
         ▼                  ▼                  ▼
  ┌──────────┐       ┌──────────┐       ┌──────────┐
  │ SPOKE 1  │       │ SPOKE 2  │       │ SPOKE 3  │
  │  Azure   │       │  AWS     │       │  vSphere │
  │  SNO     │       │  HA      │       │  HA      │
  │          │       │          │       │          │
  │ Machine  │       │ Machine  │       │ Machine  │
  │   API    │       │   API    │       │   API    │
  │ (native) │       │ (native) │       │ (native) │
  └──────────┘       └──────────┘       └──────────┘
```

---

## Hive vs RHACM

```
RHACM (Red Hat Advanced Cluster Management)
  │
  ├─ Hive              ← cluster provisioning (install/upgrade/destroy)
  ├─ MCE               ← multi-cluster engine (discovery, registration)
  ├─ Policies          ← governance (richer than SyncSet)
  ├─ Observability     ← multi-cluster metrics / alerts
  └─ Application sets  ← ArgoCD-style multi-cluster GitOps

  Hive alone  = raw cluster provisioning
  RHACM       = Hive + governance + observability + UI
```

---

## Key Objects

### ClusterDeployment — the central object

```yaml
apiVersion: hive.openshift.io/v1
kind: ClusterDeployment
metadata:
  name: cluster-azure-sno
  namespace: hive
spec:
  clusterName: azure-sno
  baseDomain: z3rox.lab
  platform:
    azure:
      region: francecentral
      credentialsSecretRef:
        name: azure-creds              # Service Principal secret
      baseDomainResourceGroupName: rg-dns
  clusterImageSetRef:
    name: okd-4-15
  provisioning:
    installConfigSecretRef:
      name: azure-sno-install-config   # contains the full InstallConfig
  installed: false                     # Hive sets to true after success
```

### ClusterImageSet — which version to install

```yaml
apiVersion: hive.openshift.io/v1
kind: ClusterImageSet
metadata:
  name: okd-4-15
spec:
  releaseImage: quay.io/openshift/okd@sha256:46b462be1e4c15ce5ab5...
```

### InstallConfig (in a Secret) — defines masters AND initial workers

```yaml
# Secret content: install-config.yaml
apiVersion: v1
baseDomain: z3rox.lab
metadata:
  name: azure-sno
controlPlane:
  name: master
  replicas: 1                          # SNO = 1 master
  platform:
    azure:
      type: Standard_D8s_v3
      hyperVGeneration: V2             # required for RHCOS UEFI
      osDisk:
        diskSizeGB: 120
compute:
  - name: worker
    replicas: 0                        # SNO = 0 dedicated workers
platform:
  azure:
    region: francecentral
    baseDomainResourceGroupName: rg-dns
```

### SyncSet — push resources to spoke clusters

```yaml
apiVersion: hive.openshift.io/v1
kind: SyncSet
metadata:
  name: spoke-machineset-extra-workers
  namespace: hive
spec:
  clusterDeploymentRefs:
    - name: cluster-azure-sno          # target spoke
  resources:
    - apiVersion: machine.openshift.io/v1beta1
      kind: MachineSet                 # push a MachineSet to the spoke
      metadata:
        name: extra-workers
        namespace: openshift-machine-api
      spec:
        replicas: 2
        # ... (spoke's native MachineSet spec)
    - apiVersion: machineconfiguration.openshift.io/v1
      kind: MachineConfig              # or push OS config
      metadata:
        name: 50-custom-ntp
```

### SelectorSyncSet — apply to multiple spokes by label

```yaml
apiVersion: hive.openshift.io/v1
kind: SelectorSyncSet
metadata:
  name: all-prod-clusters-hardening
spec:
  clusterDeploymentSelector:
    matchLabels:
      environment: production          # targets ALL prod spoke clusters
  resources:
    - # security policies, RBAC, NetworkPolicies…
```

---

## Hive Provisioning Flow

```
Admin applies ClusterDeployment
          │
          ▼
Hive Operator validates spec
          │
          ▼
ClusterProvision Job created
(runs openshift-install as a Kubernetes Pod)
          │
          ▼
openshift-install contacts cloud API (Azure/AWS…)
  ├─ creates VMs for masters (IPI)
  ├─ bootstraps Control Plane
  └─ bootstraps initial workers (from InstallConfig compute[])
          │
          ▼
ClusterDeployment.status.installed = true
          │
          ▼
Hive stores kubeconfig + kubeadmin credentials
in Secrets on the hub cluster
          │
          ▼
SyncSets applied to spoke cluster (Day-2)
  ├─ MachineSets (additional worker groups)
  ├─ MachineConfigs (OS configuration)
  ├─ RBAC / NetworkPolicies
  └─ monitoring / compliance configs
```

---

## Day-2 Operations from Hub

```
HUB (Hive)                                  SPOKE
──────────────────────────────────────────────────────────────
SyncSet      ──── push resources ──────────► MachineSet
                                             MachineConfig
                                             RBAC

ClusterDeprovision ── destroy ─────────────► cluster deleted
                                             all cloud VMs removed

Hibernate    ──── suspend ─────────────────► cluster paused
                                             VMs stopped (cost saving)
             ──── resume  ─────────────────► cluster restarted
```

---

## Your Setup (Z3ROX-lab)

```
sno-master (hub OKD SNO 4.15 — 192.168.241.10)
  │
  └─ Hive v1.1.16 (namespace: hive)
       │
       ├─ ClusterDeployment: cluster-azure-sno
       │    ├─ ClusterImageSet: okd-4-15
       │    │    └─ quay.io/openshift/okd@sha256:46b462be...
       │    ├─ InstallConfig: azure-sno-install-config
       │    │    ├─ controlPlane.replicas: 1 (SNO)
       │    │    ├─ compute.replicas: 0
       │    │    └─ hyperVGeneration: V2  ← fix in progress
       │    └─ azure-creds (sp-hive-multicluster)
       │         └─ needs Reader role for HyperVGeneration detection
       │
       └─ SyncSets (Day-2 — planned)
            ├─ MachineSets for spoke workers
            └─ Security policies
```

---

## Key Interview Points

| Question | Answer |
|---|---|
| Does Hive need a dedicated cluster? | No — any OCP/OKD cluster works as hub, even SNO |
| Hive vs HyperShift? | Hive = cluster lifecycle mgmt (IPI) / HyperShift = hosted CP (CAPI) |
| How does Hive manage spoke workers? | Via **SyncSet** pushing MachineSets to the spoke's native Machine API |
| Workers defined in Hive? | Initial count in **InstallConfig** / additional workers via **SyncSet → MachineSet** |
| RHACM relationship? | RHACM embeds Hive and adds governance, observability, and UI |
| Hub can be SNO? | ✅ Yes — that's exactly the Z3ROX-lab setup |
