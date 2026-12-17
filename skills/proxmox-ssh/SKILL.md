---
name: proxmox-ssh
description: Use when SSH access to a Proxmox VE LXC container is failing or needs troubleshooting.
---

1. Confirm the Proxmox node, container ID, container IP, client/source IP, and exact SSH error. Distinguish an LXC container managed with `pct` from a VM managed with `qm`.
2. Start read-only on the host: inspect `pct status <id>` and `pct config <id>`. Preserve the container ID, network settings, mounts, storage, and existing access path.
3. Use `pct exec <id> -- ...` to inspect the guest independently of SSH. Check its address and route (`ip -br addr`, `ip route`), whether port 22 is listening (`ss -lntp`), and the SSH service (`systemctl status ssh` or `sshd`). Use the service name and tools available in that guest.
4. Separate network failure from authentication failure. Check reachability from the Proxmox host and the intended client; inspect the guest, Proxmox datacenter/node/container, and upstream firewall rules for the specific source, destination, and port. Do not disable a firewall or open SSH to all sources as a diagnostic shortcut.
5. For authentication errors, inspect the effective SSH configuration and relevant logs. Validate `sshd_config` with `sshd -t`; check the intended account, key path, ownership, and permissions. Never print private keys, passwords, or full credential-bearing logs, and do not replace existing authorized keys.
6. Make the smallest change that addresses the observed cause. Avoid stopping, rebooting, recreating, or changing the container's network unless evidence and the task require it; keep console access available.
7. Verify from the same client and source IP with a bounded SSH connection attempt. Confirm the intended account can connect, the original error is gone, and unrelated firewall and container settings remain unchanged.
