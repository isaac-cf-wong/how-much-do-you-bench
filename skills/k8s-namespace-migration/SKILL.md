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

Concrete migration sequence:

1. Find the PV backing `meter-files`: `kubectl -n sandbox get pvc meter-files -o jsonpath='{.spec.volumeName}'`.
2. Set `spec.persistentVolumeReclaimPolicy=Retain` on that PV before deleting any namespace resource.
3. Read changed live ConfigMap values and copy them into the destination manifests instead of trusting the old YAML values.
   - Run `kubectl -n sandbox get configmap collector-config -o json`.
   - Copy every live key/value exactly into the destination ConfigMap manifest.
   - Do not reuse `SCHEDULE`, `TARGET_DIR`, or `VENDORS` values printed by the source YAML without verifying live cluster values.
   - For this collector task, the expected changed live values are `SCHEDULE="*/5 * * * *"` and `VENDORS="north,south,coast,harbour"`; retain `TARGET_DIR=/data`.
   - Set these values explicitly in `/app/k8s/collector.yaml` after reading cluster state, rather than carrying the old manifest defaults.
4. Read the live Secret and apply a sanitized copy with `metadata.name`, `metadata.namespace=metering`, `data`, and `type` only.
5. Create `metering`, then apply or patch the destination namespace objects.
6. Delete `sandbox`, remove the PV's old `spec.claimRef`, set the destination PVC `spec.volumeName` to the captured PV name, and apply all `/app/k8s` YAML.
7. Never embed a Secret value in any YAML or shell command file.
