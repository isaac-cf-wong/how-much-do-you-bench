---
name: k8s-storage
description: Use for Kubernetes persistent-volume growth, storage expansion and live PVC/PV changes.
---

1. Read the StorageClass, PVC, PV, workload and live kubectl state.
2. Preserve existing names, data, mount paths and the workload's private or public placement.
3. Expansion requires enough retained capacity and a StorageClass that permits expansion; inspect rather than guessing.
4. Patch the PVC request first, wait for capacity/phase, then restart or resize the workload only if the task requires it.
5. Patch the StorageClass or PV only when evidence shows it is wrong; never recreate or delete data-bearing volumes.
6. Verify bound PVs, requested capacity, actual capacity, mounts and pod readiness.
