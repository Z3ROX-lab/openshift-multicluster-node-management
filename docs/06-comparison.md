# 06 — Full Comparison & Interview Cheat Sheet

## The Three Models Side by Side

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DIMENSION          CLASSIC IPI            HYPERSHIFT            HIVE
  ─────────────────  ─────────────────────  ───────────────────  ──────────────────

  Scope              Node group             Node group           Full cluster
                     management             management           lifecycle

  Worker object      MachineSet             NodePool             InstallConfig
                                                                 (initial count)
                                                                 + SyncSet→MachineSet
                                                                 (Day-2)

  Node managed by    Machine API            Cluster API (CAPI)   Machine API
                     (local to cluster)     (on hub)             (on spoke, native)

  Control Plane      On the cluster         Pods on hub          On the spoke (IPI)

  Self-healing       MachineHealthCheck     autoRepair: true     MachineHealthCheck
                     (separate object)      (in NodePool)        (on spoke)

  Autoscaling        ClusterAutoscaler      autoScaling: {}      ClusterAutoscaler
                     + MachineAutoscaler    (in NodePool)        (on spoke)

  OS config          MachineConfig          MachineConfig        MachineConfig
                     (local)                (injected via        (via SyncSet)
                                            NodePool.config)

  Multi-cluster      ❌ not native          ❌ not native        ✅ native
  management

  Hub required?      ❌ no                  ✅ yes (mgmt         ✅ yes (hub cluster)
                                            cluster)

  Use case           Standard OCP           High-density         Fleet management
                     cluster                multi-cluster        cluster provisioning

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## OpenShift vs Kubernetes Vanilla

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  NEED                    KUBERNETES VANILLA         OPENSHIFT
  ──────────────────────  ───────────────────────    ─────────────────────

  Manage Pods             ReplicaSet / Deployment    ReplicaSet / Deployment

  Manage Nodes            ❌ manual                  ✅ MachineSet
                          or CAPI (external add-on)  (Machine API — native)

  Node self-healing       ❌ not native              ✅ MachineHealthCheck

  Node autoscaling        CAPI + Cluster Autoscaler  MachineAutoscaler
                                                     + ClusterAutoscaler

  OS node config          ❌ manual                  ✅ MachineConfig / RHCOS
                          (cloud-init, Ansible…)

  Multi-cluster mgmt      ❌ not native              ✅ Hive / RHACM

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Operator Types — Core vs OLM

```
┌───────────────────────────────────────────────────────────────────┐
│  CORE OPERATORS (managed by CVO)                                  │
│  ─────────────────────────────                                    │
│  ├─ Deployed automatically at cluster install                     │
│  ├─ Embedded in the release image                                 │
│  ├─ Cannot be removed (CVO reverts any manual change)             │
│  ├─ Updated WITH the cluster (oc adm upgrade)                     │
│  ├─ Always in openshift-* namespaces                              │
│  └─ NOT in OperatorHub                                            │
│                                                                   │
│  Examples:                                                        │
│  Machine API Operator       (openshift-machine-api)               │
│  Cluster Version Operator   (openshift-cluster-version)           │
│  Ingress Operator           (openshift-ingress-operator)          │
│  DNS Operator               (openshift-dns-operator)              │
│  Network Operator           (openshift-network-operator)          │
│  Image Registry Operator    (openshift-image-registry)            │
│  ControlPlaneMachineSet Op  (openshift-machine-api)               │
├───────────────────────────────────────────────────────────────────┤
│  OPTIONAL OPERATORS (managed by OLM — OperatorHub)               │
│  ─────────────────────────────────────────────────────            │
│  ├─ Installed manually by admin                                   │
│  ├─ Updated independently                                         │
│  ├─ Removable                                                     │
│  └─ Discoverable in OperatorHub                                   │
│                                                                   │
│  Examples:                                                        │
│  Hive Operator              ← you installed manually              │
│  ArgoCD Operator                                                  │
│  Vault Operator (Hashicorp)                                       │
│  Grafana Operator                                                 │
│  Loki Operator                                                    │
└───────────────────────────────────────────────────────────────────┘
```

---

## Complete Object Map

```
                    OPENSHIFT NODE MANAGEMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  CVO (Cluster Version Operator)
    │
    └─► Machine API Operator
              │
    ┌─────────┼──────────────────────────────────┐
    │         │                                  │
    ▼         ▼                                  ▼
MachineSet  ControlPlaneMachineSet      MachineHealthCheck
    │        (masters — GA 4.12+)            │
    │                                        │ watches
    ▼                                        ▼
Machine ◄────────────────────────────── replaces if unhealthy
    │
    ▼
Node
    │
    ▼
MachineConfigPool ◄── MachineConfig (OS config)
    │
    ▼
machine-config-daemon (DaemonSet)
    │
    ▼
RHCOS (immutable OS)

  ┌─ Autoscaling path ──────────────────────────────────────────┐
  │  ClusterAutoscaler → MachineAutoscaler → MachineSet.replicas │
  └─────────────────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Interview Q&A — Master List

| Question | Answer |
|---|---|
| **MachineSet vs MachineConfig?** | MachineSet = infra provisioning (VM/node) / MachineConfig = OS configuration (files, services, kernel) |
| **MachineSet vs DeploymentConfig?** | MachineSet manages **nodes** / DeploymentConfig manages **pods** |
| **MachineSet vs NodePool?** | Same concept, different engine: Machine API (OCP) vs CAPI (HyperShift) |
| **MachineSet vs ClusterDeployment?** | MachineSet = node group / ClusterDeployment = full cluster lifecycle |
| **MachineHealthCheck vs MachineAutoscaler?** | HealthCheck = **self-healing** (replace broken nodes) / Autoscaler = **scaling** (add/remove nodes) |
| **Machine API Operator in OperatorHub?** | ❌ — core operator managed by CVO, not OLM |
| **All nodes same type in a MachineSet?** | ✅ — one template per MachineSet. Multiple MachineSets for different node types |
| **Workers without MachineSet?** | ✅ — UPI, bare metal manual, SNO (master=worker) |
| **Who manages masters?** | ControlPlaneMachineSet (CPMS, GA since OCP/OKD 4.12) |
| **Namespace of MachineSet?** | Always `openshift-machine-api` |
| **MachineSet requires IPI only?** | No — works with any Machine API provider (Azure, AWS, vSphere, Agent/bare-metal) |
| **Kubernetes vanilla equivalent?** | No native equivalent — CAPI is the upstream optional equivalent |
| **Hive needs dedicated cluster?** | No — any OCP/OKD cluster works as hub, even SNO |
| **How Hive manages spoke workers Day-2?** | Via **SyncSet** pushing MachineSets to spoke's native Machine API |
| **HyperShift Control Plane location?** | Pods on the hub (management cluster) — NOT on the guest cluster |
| **HyperShift worker location?** | External infra VMs (Azure/AWS) — NOT on the hub |
| **CAPI vs Machine API?** | CAPI = upstream Kubernetes project for node provisioning (used by HyperShift) / Machine API = OpenShift native (used by classic OCP) |
| **What is HyperVGeneration?** | Azure VM property: Gen1 (BIOS/legacy) vs Gen2 (UEFI). RHCOS requires Gen2. Hive/CAPI need to detect it or it must be specified explicitly |
| **RHACM vs Hive?** | Hive = raw cluster provisioning / RHACM = Hive + governance + observability + UI |
| **Delete MachineSet = delete nodes?** | ❌ not by default — scale to 0 first, or use `--cascade=foreground` |
| **maxUnhealthy in MachineHealthCheck?** | Safety guard — prevents mass deletion during global network outages |
