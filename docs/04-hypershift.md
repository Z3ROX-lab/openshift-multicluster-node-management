# 04 — HyperShift & NodePools

## Definition

HyperShift is an OpenShift add-on that enables **Hosted Control Planes (HCP)** —
the Control Plane of a cluster runs as **Pods on a management cluster (hub)**,
while the workers run on external infrastructure.

NodePools are the HyperShift equivalent of MachineSets — but richer and built on **Cluster API (CAPI)**.

---

## Why Not MachineSets?

```
CLASSIC OPENSHIFT (IPI)          HYPERSHIFT
────────────────────────────     ────────────────────────────
Machine API Operator lives        No Machine API on guest cluster
ON the cluster                   Control Plane is EXTERNAL (hub pods)

MachineSets work because          MachineSets would have no operator
the operator is local              to reconcile them on guest cluster

→ MachineSet ✅                   → NodePool ✅ (hub-side, CAPI-backed)
```

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                  MANAGEMENT CLUSTER (HUB)                        │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  HyperShift Operator                                       │  │
│  │                                                            │  │
│  │  HostedCluster CR ──────────────────────────────────────┐  │  │
│  │  (identifies the guest cluster)                         │  │  │
│  │                                                         │  │  │
│  │  NodePool CR                                            │  │  │
│  │  ├─ replicas: 3                                         │  │  │
│  │  ├─ platform: Azure / AWS / KubeVirt / Agent            │  │  │
│  │  ├─ autoScaling: {min: 2, max: 6}   ← built-in         │  │  │
│  │  └─ autoRepair: true                ← built-in          │  │  │
│  │       │                                                  │  │  │
│  │       └──► CAPI MachineDeployment                        │  │  │
│  │                  └──► CAPI MachineSet                    │  │  │
│  │                            └──► CAPI Machine             │  │  │
│  └────────────────────────────────────────────────────────┘  │  │
│                                                                  │
│  ┌──────────────────────────────────────────┐                   │
│  │  Hosted Control Plane (HCP) namespace    │                   │
│  │                                          │                   │
│  │  kube-apiserver   (Pod) ◄────────────────┼── guest cluster   │
│  │  etcd             (Pod)   API endpoint   │   users connect   │
│  │  kube-controller  (Pod)                  │   here            │
│  │  kube-scheduler   (Pod)                  │                   │
│  │  openshift-oauth  (Pod)                  │                   │
│  └──────────────────────────────────────────┘                   │
└──────────────────────────────────────────────────────────────────┘
                              │
                              │  CAPI provisions VMs
                              │  (Azure, AWS, GCP…)
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│               GUEST CLUSTER (worker nodes only)                  │
│                                                                  │
│   node-1 (worker)    node-2 (worker)    node-3 (worker)         │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│   │  kubelet    │    │  kubelet    │    │  kubelet    │         │
│   │  CRI-O      │    │  CRI-O      │    │  CRI-O      │         │
│   │  Pods…      │    │  Pods…      │    │  Pods…      │         │
│   └─────────────┘    └─────────────┘    └─────────────┘         │
│                                                                  │
│   NO Control Plane here                                          │
│   NO Machine API here                                           │
└──────────────────────────────────────────────────────────────────┘
```

---

## NodePool vs MachineSet

```
┌──────────────────────┬────────────────────────────────────────────┐
│  Criteria            │  MachineSet          NodePool               │
├──────────────────────┼──────────────────────────────────────────── │
│  API                 │  machine.openshift.  hypershift.openshift.  │
│                      │  io/v1beta1          io/v1beta1             │
├──────────────────────┼──────────────────────────────────────────── │
│  Namespace           │  openshift-          cluster's namespace    │
│                      │  machine-api         (e.g. "clusters")      │
├──────────────────────┼──────────────────────────────────────────── │
│  Context             │  OCP classic IPI     HyperShift only        │
├──────────────────────┼──────────────────────────────────────────── │
│  Infra engine        │  Machine API         Cluster API (CAPI)     │
├──────────────────────┼──────────────────────────────────────────── │
│  Self-healing        │  MachineHealthCheck  autoRepair: true       │
│                      │  (separate object)   (built-in)             │
├──────────────────────┼──────────────────────────────────────────── │
│  Autoscaling         │  MachineAutoscaler   autoScaling: {}        │
│                      │  (separate object)   (built-in)             │
├──────────────────────┼──────────────────────────────────────────── │
│  Upgrade strategy    │  MachineConfig       upgradeType: Replace   │
│                      │  + drain             or InPlace             │
└──────────────────────┴────────────────────────────────────────────┘
```

---

## NodePool YAML

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: NodePool
metadata:
  name: cluster-azure-workers
  namespace: clusters                      # same ns as HostedCluster
spec:
  clusterName: my-hostedcluster           # references the HostedCluster
  replicas: 3
  release:
    image: quay.io/openshift-release-dev/ocp-release:4.15.0-x86_64
  platform:
    type: Azure
    azure:
      vmsize: Standard_D4s_v3
      diskSizeGB: 120
      availabilityZone: "1"
      imageID: /subscriptions/.../images/rhcos-4.15
  management:
    upgradeType: Replace                   # drain + new VM on upgrade
    autoRepair: true                       # self-healing built-in
  autoScaling:                             # autoscaling built-in
    min: 2
    max: 6
  config:
    items:
      - apiVersion: machineconfiguration.openshift.io/v1
        kind: MachineConfig                # inject OS config from hub
        metadata:
          name: 50-custom-chrony
```

---

## CAPI Internal Objects (do not touch directly)

```
NodePool (you manage this)
    │
    └──► CAPI MachineDeployment (auto-created)
              │
              └──► CAPI MachineSet (auto-created)
                        │
                        └──► CAPI Machine (auto-created)
                                  │
                                  └──► VM (Azure/AWS/GCP)

  → You ONLY interact with NodePool
  → CAPI objects are internal implementation details
```

---

## HyperVGeneration & Azure

RHCOS requires **UEFI / Gen2** VMs on Azure.
HyperShift/CAPI needs to know the HyperV generation of the target VM size.

```
NodePool specifies vmsize: Standard_D8s_v3
          │
          ▼
CAPI Azure provider queries Azure API
"is Standard_D8s_v3 Gen1 or Gen2 capable?"
          │
          ├─► Service Principal has Reader role → auto-detected ✅
          │
          └─► SP missing Reader role → error
                    │
                    ▼
              Fix Option A: grant Reader role to SP
              az role assignment create \
                --assignee <sp-client-id> \
                --role Reader \
                --scope /subscriptions/<id>

              Fix Option B: specify in NodePool/InstallConfig
              hyperVGeneration: V2
```

---

## Key Interview Points

| Question | Answer |
|---|---|
| Why NodePool instead of MachineSet in HyperShift? | No Machine API on guest cluster — CP is external pods on hub |
| Where do workers run in HyperShift? | External infra (Azure/AWS VMs) — NOT on the hub |
| What is CAPI? | Cluster API — upstream Kubernetes project for node provisioning, used by HyperShift |
| HostedCluster vs NodePool? | HostedCluster = CP definition / NodePool = worker group definition |
| Can HyperShift autoscale? | ✅ via `autoScaling` field built into NodePool spec |
