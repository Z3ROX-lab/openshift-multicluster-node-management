# 02 — Autoscaling & Self-Healing

## Two Distinct Mechanisms

```
┌──────────────────────────────────────────────────────────────────┐
│  AUTOSCALING                        SELF-HEALING                 │
│  (add/remove nodes)                 (replace broken nodes)       │
│                                                                  │
│  ClusterAutoscaler                  MachineHealthCheck           │
│  MachineAutoscaler                                               │
│                                                                  │
│  triggered by:                      triggered by:                │
│  - Pod Pending (not enough          - Node NotReady > timeout    │
│    resources)                       - Node Unknown  > timeout    │
│  - Node idle > 10min (scale down)                               │
└──────────────────────────────────────────────────────────────────┘
```

---

## Autoscaling Architecture

```
         ClusterAutoscaler
  ┌───────────────────────────────────┐
  │  maxNodesTotal: 20                │  ← global cluster ceiling
  │  scaleDown.enabled: true          │
  │  scaleDown.delayAfterAdd: 10m     │
  │  scaleDown.unneededTime: 10m      │
  └───────────────┬───────────────────┘
                  │ decides WHEN to scale
                  │ (watches Pod scheduler events)
                  ▼
         MachineAutoscaler (one per MachineSet)
  ┌───────────────────────────────────┐
  │  minReplicas: 2                   │  ← floor
  │  maxReplicas: 6                   │  ← ceiling per MachineSet
  │  scaleTargetRef:                  │
  │    kind: MachineSet               │
  │    name: cluster-worker-az1       │
  └───────────────┬───────────────────┘
                  │ adjusts spec.replicas
                  ▼
              MachineSet
  ┌───────────────────────────────────┐
  │  spec.replicas: (dynamic)         │
  └───────────────┬───────────────────┘
                  │ creates / deletes
                  ▼
              Machine → Node
```

---

## Scale-Up Flow

```
Developer deploys app with 10 replicas
          │
          ▼
Kubernetes scheduler cannot place some Pods
(insufficient CPU/Memory on existing nodes)
          │
          ▼
Pods remain in Pending state
          │
          ▼
ClusterAutoscaler detects Pending Pods
          │
          ▼
ClusterAutoscaler finds a MachineAutoscaler
that can accommodate the Pods (below maxReplicas)
          │
          ▼
MachineAutoscaler increases MachineSet.spec.replicas
          │
          ▼
Machine API Operator creates new Machine
          │
          ▼
VM provisioned on cloud provider
          │
          ▼
Node joins cluster → Ready
          │
          ▼
Scheduler places Pending Pods on new node ✅
```

---

## Scale-Down Flow

```
Node has been underutilized for > 10 minutes
(configurable via scaleDown.unneededTime)
          │
          ▼
ClusterAutoscaler checks:
  - No Pods with PodDisruptionBudget blocking eviction
  - No Pods with local storage
  - Node is not the last one
          │
          ▼
Node cordoned (no new Pods scheduled here)
          │
          ▼
Pods drained (evicted and rescheduled elsewhere)
          │
          ▼
MachineAutoscaler decreases MachineSet.spec.replicas
          │
          ▼
Machine deleted → VM destroyed on cloud provider ✅
```

---

## YAML Examples

```yaml
# ClusterAutoscaler — global settings
apiVersion: autoscaling.openshift.io/v1
kind: ClusterAutoscaler
metadata:
  name: default
spec:
  resourceLimits:
    maxNodesTotal: 20
  scaleDown:
    enabled: true
    delayAfterAdd: 10m
    unneededTime: 10m
    utilizationThreshold: "0.4"  # node < 40% used → candidate for removal
```

```yaml
# MachineAutoscaler — per MachineSet
apiVersion: autoscaling.openshift.io/v1beta1
kind: MachineAutoscaler
metadata:
  name: autoscaler-worker-az1
  namespace: openshift-machine-api
spec:
  minReplicas: 2
  maxReplicas: 6
  scaleTargetRef:
    apiVersion: machine.openshift.io/v1beta1
    kind: MachineSet
    name: cluster-worker-az1
```

---

## Self-Healing: MachineHealthCheck

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineHealthCheck
metadata:
  name: worker-health-check
  namespace: openshift-machine-api
spec:
  selector:
    matchLabels:
      machine.openshift.io/cluster-api-machineset: cluster-worker-az1
  unhealthyConditions:
    - type: Ready
      status: "False"
      timeout: 300s       # node NotReady for 5min → Machine deleted & recreated
    - type: Ready
      status: Unknown
      timeout: 300s       # node unreachable for 5min → same
  maxUnhealthy: 40%       # safety: don't replace if > 40% are already unhealthy
                          # (prevents mass deletion during network outage)
```

---

## MachineHealthCheck Flow

```
Node becomes NotReady
        │
        ▼
MachineHealthCheck timer starts (300s)
        │
        ├──► Node recovers before timeout → nothing happens ✅
        │
        └──► Timeout reached
                  │
                  ▼
            Check maxUnhealthy:
            < 40% unhealthy ?
                  │
            ┌─────┴──────┐
            │            │
            ▼            ▼
          YES            NO
            │            │
            ▼            ▼
      Machine         Do nothing
      deleted         (safety guard)
            │         log warning
            ▼
      MachineSet
      creates new
      Machine
            │
            ▼
      New node
      joins cluster ✅
```

---

## Summary: Who Does What

```
┌──────────────────────┬────────────────────────────────────────┐
│  Object              │  Role                                  │
├──────────────────────┼────────────────────────────────────────┤
│  ClusterAutoscaler   │  Global policy: WHEN and HOW MUCH      │
│                      │  to scale across all MachineSets       │
├──────────────────────┼────────────────────────────────────────┤
│  MachineAutoscaler   │  Per-MachineSet: min/max boundaries    │
│                      │  translates CA decisions into replicas │
├──────────────────────┼────────────────────────────────────────┤
│  MachineSet          │  Maintains desired replica count       │
│                      │  creates/deletes Machines              │
├──────────────────────┼────────────────────────────────────────┤
│  MachineHealthCheck  │  Self-healing ONLY (not scaling)       │
│                      │  replaces broken nodes automatically   │
└──────────────────────┴────────────────────────────────────────┘
```
