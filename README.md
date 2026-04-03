# OpenShift Node Management — Complete Reference

> A comprehensive guide covering MachineSets, Machine API, HyperShift NodePools, Hive ClusterDeployments,
> and their relationships. Built as an interview preparation reference for OpenShift platform engineers.

---

## 📚 Table of Contents

| # | Topic | Description |
|---|---|---|
| [01](docs/01-machinesets.md) | **MachineSets** | Core concept, anatomy, lifecycle, commands |
| [02](docs/02-autoscaling.md) | **Autoscaling & Self-Healing** | ClusterAutoscaler, MachineAutoscaler, MachineHealthCheck |
| [03](docs/03-machineconfig.md) | **MachineConfig & MachineConfigPool** | RHCOS OS management |
| [04](docs/04-hypershift.md) | **HyperShift & NodePools** | Hosted Control Plane, CAPI, NodePools |
| [05](docs/05-hive.md) | **Hive & Hub-and-Spoke** | ClusterDeployment, SyncSet, fleet management |
| [06](docs/06-comparison.md) | **Full Comparison** | MachineSets vs NodePools vs Hive vs Kubernetes vanilla |

---

## 🗺️ Big Picture

```
                        OPENSHIFT NODE MANAGEMENT LANDSCAPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  KUBERNETES VANILLA          OPENSHIFT CLASSIC        HYPERSHIFT        HIVE
  ──────────────────          ─────────────────        ──────────        ────
  Manual node mgmt            Machine API Operator     CAPI              IPI install
  or CAPI (external)                │                     │              + spoke mgmt
                                    │                     │
                              MachineSet             NodePool
                                    │                     │
                              Machine                CAPI Machine
                                    │                     │
                              Node (worker)          Node (worker)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  OPERATOR TYPE         Core Operator (CVO)      Optional Operator (OLM)
  ───────────────       ───────────────────      ───────────────────────
  Machine API Operator  ✅ auto-installed         ❌ not in OperatorHub
  Hive Operator         ❌                        ✅ OperatorHub / manual
  ArgoCD Operator       ❌                        ✅ OperatorHub

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## ⚡ Quick Reference — Key Distinctions

| Question | Answer |
|---|---|
| MachineSet vs MachineConfig ? | MachineSet = **infra provisioning** / MachineConfig = **OS configuration** |
| MachineSet vs NodePool ? | MachineSet = Machine API (OCP classic) / NodePool = CAPI (HyperShift) |
| MachineSet vs ClusterDeployment ? | MachineSet = node group / ClusterDeployment = full cluster lifecycle |
| Machine API Operator in OperatorHub ? | ❌ — it's a **core operator** managed by CVO |
| Workers without MachineSet ? | ✅ — UPI, bare metal manual, SNO master=worker |
| All nodes in a MachineSet same type ? | ✅ — one template per MachineSet, multiple MachineSets for variety |
| MachineHealthCheck vs MachineAutoscaler ? | HealthCheck = **self-healing** / Autoscaler = **scaling** |
| Kubernetes vanilla equivalent ? | ❌ no native equivalent — CAPI is the upstream equivalent (optional) |

---

## 🔗 Related Projects (Z3ROX-lab)

- [`openshift-okd-hive-multicluster-platform`](https://github.com/Z3ROX-lab/openshift-okd-hive-multicluster-platform) — Hive multi-cluster hub on OKD SNO
- [`okd-hypershift-security-platform`](https://github.com/Z3ROX-lab/okd-hypershift-security-platform) — HyperShift hosted cluster on Azure
- [`Openshift-OKD-SNO-Airgap-workstation`](https://github.com/Z3ROX-lab/Openshift-OKD-SNO-Airgap-workstation) — SNO airgap with GitOps stack
