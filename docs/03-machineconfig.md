# 03 — MachineConfig & MachineConfigPool

## Definition

**MachineConfig** manages the **OS-level configuration** of RHCOS (Red Hat CoreOS) nodes.
It is completely separate from MachineSet — MachineSet provisions nodes, MachineConfig configures them.

RHCOS is an **immutable OS** — you never SSH and edit files manually.
All OS changes go through MachineConfig → rendered → applied via `machine-config-daemon`.

---

## Architecture

```
MachineConfig objects (MC)
  ├─ 00-master          (base master config)
  ├─ 00-worker          (base worker config)
  ├─ 01-master-ssh      (SSH keys)
  ├─ 50-chrony          (custom NTP — user defined)
  ├─ 50-worker-kernel   (custom kernel args — user defined)
  └─ 99-gpu-udev        (custom udev rules — user defined)
          │
          ▼
  MachineConfigPool (MCP)
  ┌──────────────────────────────────────────────────────┐
  │  pool: master                  pool: worker          │
  │  ─────────────                 ─────────────         │
  │  selects nodes with            selects nodes with    │
  │  role=master                   role=worker           │
  │                                                      │
  │  rendered-master-<hash>        rendered-worker-<hash>│
  │  (merged MC for masters)       (merged MC for workers│
  └──────────────────┬─────────────────────┬────────────┘
                     │                     │
                     ▼                     ▼
           master nodes              worker nodes
                     │                     │
                     ▼                     ▼
          machine-config-daemon     machine-config-daemon
          (DaemonSet on each node)
                     │
                     ▼
          applies config → reboots node if needed
```

---

## What MachineConfig Can Manage

```
MachineConfig
  │
  ├─ /etc files            (chrony.conf, sysctl.conf, registries.conf…)
  ├─ systemd units          (custom services, drop-ins)
  ├─ kernel arguments       (hugepages, selinux, iommu…)
  ├─ SSH authorized_keys    (access management)
  ├─ LUKS / disk encryption (at-rest encryption)
  └─ container runtime cfg  (CRI-O config, registries mirrors)
```

---

## MachineConfig Example

```yaml
# Custom NTP configuration for all workers
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 50-worker-chrony
  labels:
    machineconfiguration.openshift.io/role: worker   # targets worker MCP
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
        - path: /etc/chrony.conf
          mode: 0644
          contents:
            source: data:,pool%20ntp.example.com%20iburst%0A...
    systemd:
      units:
        - name: chronyd.service
          enabled: true
```

---

## MachineConfigPool Example

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: worker-gpu                          # custom pool for GPU nodes
spec:
  machineConfigSelector:
    matchExpressions:
      - key: machineconfiguration.openshift.io/role
        operator: In
        values: [worker, worker-gpu]        # inherits worker + gpu configs
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/worker-gpu: "" # targets GPU-labeled nodes
```

---

## Update Flow (Rolling)

```
Admin applies new MachineConfig
          │
          ▼
MachineConfigPool renders new merged config
(rendered-worker-<newhash>)
          │
          ▼
MachineConfigPool enters: UPDATING state
          │
          ▼
machine-config-daemon on node-1:
  ├─ cordon node
  ├─ drain pods
  ├─ apply new config
  ├─ reboot (if needed)
  └─ uncordon → node-1 DONE
          │
          ▼
machine-config-daemon on node-2...
(rolling, respects maxUnavailable: 1 by default)
          │
          ▼
MachineConfigPool enters: UPDATED state ✅
```

---

## MachineConfig vs MachineSet

```
┌─────────────────────────────────────────────────────────────┐
│                    MachineSet                               │
│  - WHAT node to create (VM size, AZ, network…)             │
│  - HOW MANY nodes                                          │
│  - WHEN to replace (via MachineHealthCheck)                │
│  → Infrastructure provisioning layer                       │
├─────────────────────────────────────────────────────────────┤
│                    MachineConfig                            │
│  - WHAT is on the node OS (files, services, kernel…)       │
│  - HOW the node is configured                              │
│  - WHAT OS version / Ignition config                       │
│  → OS configuration layer                                  │
└─────────────────────────────────────────────────────────────┘

  Both can coexist:
  MachineSet    → creates the node (VM)
  MachineConfig → configures the OS on that node
```

---

## Key Commands

```bash
# List MachineConfigs
oc get machineconfig

# List MachineConfigPools and their status
oc get mcp

# Watch rolling update progress
oc get mcp -w

# Check which MC is rendered for a pool
oc get mc | grep rendered

# Check daemon status on a node
oc describe node <node> | grep machine-config

# Force a MCP pause (stop rolling updates temporarily)
oc patch mcp worker --type=merge -p '{"spec":{"paused":true}}'
```
