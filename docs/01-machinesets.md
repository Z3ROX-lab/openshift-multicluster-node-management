# 01 — MachineSets

## Definition

A **MachineSet** is a Kubernetes Custom Resource (`machine.openshift.io/v1beta1`) managed by the
**Machine API Operator** (a core OpenShift operator, deployed automatically by CVO).

It maintains a desired number of **Machine** objects — exactly like a `ReplicaSet` manages Pods.
Each Machine maps to a real VM on the underlying cloud provider.

> ⚠️ The MachineSet is a **CR (Custom Resource)**, not an Operator.
> The **Machine API Operator** is the operator that watches and reconciles MachineSets.

---

## Architecture Overview

```
OPENSHIFT CONTROL PLANE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌─────────────────────────────────────────────────────────┐
  │  CVO (Cluster Version Operator)                         │
  │  reads release image → deploys all core operators       │
  └────────────────────────┬────────────────────────────────┘
                           │ deploys & reconciles
                           ▼
                ┌──────────────────────┐
                │  Machine API Operator │  ← core operator
                │  ns: openshift-      │    auto-installed
                │      machine-api     │    NOT in OperatorHub
                └──────────┬───────────┘
                           │ watches
                           ▼
              ┌────────────────────────────┐
              │         MachineSet         │
              │  spec.replicas: 3          │
              │  spec.template: <spec>     │  ← one template
              │  spec.selector: labels     │     = all nodes same type
              └────┬──────────┬──────────┬─┘
                   │          │          │
                   ▼          ▼          ▼
             ┌─────────┐ ┌─────────┐ ┌─────────┐
             │ Machine │ │ Machine │ │ Machine │  ← Kubernetes objects
             │  node-1 │ │  node-2 │ │  node-3 │
             └────┬────┘ └────┬────┘ └────┬────┘
                  │           │           │
                  ▼           ▼           ▼
             ┌────────┐  ┌────────┐  ┌────────┐
             │  VM    │  │  VM    │  │  VM    │  ← real infra
             │ Azure  │  │ Azure  │  │ Azure  │    AWS / GCP
             │ AWS    │  │ AWS    │  │ AWS    │    vSphere...
             └────────┘  └────────┘  └────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Machine API Object Hierarchy

```
ClusterVersionOperator
       │
       └─► Machine API Operator
                  │
       ┌──────────┼──────────────────────┐
       │          │                      │
       ▼          ▼                      ▼
MachineSet  MachineHealthCheck   ControlPlaneMachineSet
       │          │                  (masters, GA 4.12+)
       │          │ watches
       ▼          ▼
   Machine ◄──────── replaced if unhealthy
       │
       ▼
  Node (Kubernetes)
       │
       ▼
  MachineConfigPool (applies OS config via MachineConfig)
```

---

## MachineSet Anatomy (Azure example)

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineSet
metadata:
  name: cluster-worker-francecentral     # convention: <cluster>-<role>-<AZ>
  namespace: openshift-machine-api       # always this namespace
  labels:
    machine.openshift.io/cluster-api-cluster: <cluster-id>
spec:
  replicas: 3                            # desired number of nodes
  selector:
    matchLabels:
      machine.openshift.io/cluster-api-machineset: cluster-worker-francecentral
  template:
    metadata:
      labels:
        machine.openshift.io/cluster-api-machine-role: worker
        machine.openshift.io/cluster-api-machine-type: worker
        machine.openshift.io/cluster-api-machineset: cluster-worker-francecentral
    spec:
      providerSpec:
        value:
          apiVersion: azureproviderconfig.openshift.io/v1beta1
          kind: AzureMachineProviderSpec
          vmSize: Standard_D4s_v3
          image:
            resourceID: /resourceGroups/.../images/okd-rhcos
          osDisk:
            diskSizeGB: 128
            managedDisk:
              storageAccountType: Premium_LRS
          location: francecentral
          networkResourceGroup: rg-network
          vnet: vnet-cluster
          subnet: subnet-workers
          hyperVGeneration: V2            # ← required for RHCOS (UEFI)
          userDataSecret:
            name: worker-user-data        # Ignition config
          credentialsSecret:
            name: azure-cloud-credentials
      taints:                             # optional: dedicated nodes
        - key: dedicated
          value: gpu
          effect: NoSchedule
```

---

## Machine Lifecycle

```
MachineSet controller detects missing replicas
              │
              ▼
        Machine created
        phase: Provisioning
              │
              ├──────────────────────────────► Error
              │                                    │
              ▼                              phase: Failed
    Cloud API called                              │
    (Azure VM create /                     Machine deleted
     AWS RunInstances…)                    and recreated
              │
              ▼
    VM boots + Ignition runs
    RHCOS configured
    phase: Provisioned
              │
              ▼
    Kubelet starts
    Node joins cluster
    phase: Running
              │
    ┌─────────┴──────────┐
    │                    │
    ▼                    ▼
Node: Ready        Node: NotReady
                        │
                        └─► MachineHealthCheck
                            triggers Machine deletion
                            → MachineSet recreates it
```

---

## Multi-AZ Best Practice

```
REGION: francecentral
┌───────────────────────────────────────────────────────────────┐
│                                                               │
│   AZ-1                      AZ-2                  AZ-3       │
│   ┌───────────────┐          ┌───────────────┐   ┌────────┐  │
│   │ MachineSet-A  │          │ MachineSet-B  │   │ MS-C   │  │
│   │ replicas: 2   │          │ replicas: 2   │   │ reps:2 │  │
│   │  M1   M2      │          │  M3   M4      │   │ M5  M6 │  │
│   └───────────────┘          └───────────────┘   └────────┘  │
│                                                               │
│   1 MachineSet per AZ → HA + load distribution               │
│   Different types   → multiple MachineSets per AZ            │
└───────────────────────────────────────────────────────────────┘
                          │
                          ▼ all join
                ┌──────────────────────┐
                │   OpenShift Cluster  │
                └──────────────────────┘
```

---

## When MachineSet is NOT used

```
┌──────────────────────────────────────────────────────────────┐
│  SCENARIO            │  MachineSet ?  │  WHY                 │
├──────────────────────┼────────────────┼──────────────────────┤
│  IPI (AWS/Azure/GCP) │  ✅ YES        │  Machine API active  │
│  vSphere / OpenStack │  ✅ YES        │  provider supported  │
│  Bare metal (Agent)  │  ✅ YES        │  Agent provider      │
│  UPI                 │  ❌ NO         │  admin manages VMs   │
│  SNO                 │  ❌ (replicas=0)│  master = worker    │
│  HyperShift          │  ❌ NO         │  NodePool instead    │
└──────────────────────────────────────────────────────────────┘
```

---

## Essential Commands

```bash
# List all MachineSets
oc get machinesets -n openshift-machine-api

# Describe a MachineSet
oc describe machineset <name> -n openshift-machine-api

# Scale manually
oc scale machineset <name> --replicas=5 -n openshift-machine-api

# Patch replicas
oc patch machineset <name> -n openshift-machine-api \
  --type=merge -p '{"spec":{"replicas":4}}'

# List all Machines and their phases
oc get machines -n openshift-machine-api

# Watch machine provisioning in real time
oc get machines -n openshift-machine-api -w

# Describe a specific machine (events, errors)
oc describe machine <machine-name> -n openshift-machine-api
```

---

## Key Interview Points

| Question | Answer |
|---|---|
| MachineSet vs MachineConfig ? | MachineSet = **node provisioning**, MachineConfig = **OS config** |
| MachineSet vs DeploymentConfig ? | MachineSet manages **nodes**, DeploymentConfig manages **pods** |
| Who manages masters ? | **ControlPlaneMachineSet** (CPMS, GA since 4.12) |
| Namespace ? | Always `openshift-machine-api` |
| All nodes same type in a MachineSet ? | ✅ Yes — one template, same VM size, AZ, labels |
| Delete MachineSet = delete Machines ? | ❌ Not by default — scale to 0 first or use `--cascade=foreground` |
| RHCOS mandatory ? | ✅ Yes for Machine API managed nodes — immutable OS via Ignition |
| Machine API Operator in OperatorHub ? | ❌ No — core operator deployed by CVO |
