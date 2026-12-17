---
name: k8s-namespace-migration
description: Move Kubernetes workloads and persisted state between namespaces without losing data or leaking credentials.
---

For namespace migrations:

1. Inspect every manifest, ConfigMap, Secret, workload, Service, PVC, and PV before changing resources.
2. Read live cluster state as the source of truth for values changed outside the manifests.
3. Preserve workload names, container image, labels, commands, ports, environment references, mounts, and mounted volumes.
4. Preserve Secrets and ConfigMaps by applying their same data into the destination namespace, but never write passwords into plaintext manifest files or Git.
5. For a reclaiming storage class, patch the PV's `persistentVolumeReclaimPolicy` to `Retain` before deleting the namespace or PVC.
6. Capture the PV name and move or recreate the PVC so it binds the same volume.
7. Remove `claimRef` or other old-namespace binding fields when required, while preserving the volume data directory.
8. Change namespace fields and PVC references in deployable files, then apply the complete `/app/k8s` directory.
9. Verify readiness, endpoints, ConfigMaps, Secrets, mounted files, the old namespace deletion, and idempotent redeploy behavior.
