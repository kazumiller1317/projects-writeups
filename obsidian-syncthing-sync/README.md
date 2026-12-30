# Obsidian + Syncthing Sync — Private Multi-Device Vault

## Architecture & Stack

* **Hypervisor:** Proxmox VE on a refurbished mini PC (16 GB RAM, 512 GB NVMe)
* **Overlay Network:** Tailscale (encrypted peer-to-peer and hub traffic with no exposed router ports)
* **Sync Hub (`<ct-id>`):** Dedicated Linux LXC container running Syncthing on the tailnet (Web UI accessed privately over Tailscale)
* **Endpoints:** Desktop workstation (`<workstation>`), secondary devices/mobile clients, and isolated vault paths

## Key Decisions & Trade-offs

* **Dedicated LXC hub vs. direct mesh only:** Used the Proxmox LXC as a persistent staging/backup node so updates and recovery work even when laptops or phones are offline.
* **Excluded cloud-managed folders:** Kept the vault outside cloud-synced paths (such as OneDrive) to prevent competing sync engines and file locks.
* **`.stignore` hygiene:** Filtered OS metadata, temporary files, cache, and volatile editor state to reduce `.sync-conflict` files while keeping vault content consistent.
* **Encrypted / untrusted-node awareness:** Kept in mind the difference between transport security (Tailscale) and encryption/decryption boundaries on remote/untrusted nodes.

## Setup & Troubleshooting Summary

1. **Container & Tailscale prep:** Provisioned the LXC container (checking unprivileged vs. privileged constraints and `tailscaled` connectivity) and separated host vs. container contexts during administration.
2. **Client service & pairing:** Installed and enabled the user-level Syncthing service on the workstation, verified local UI binding, and paired nodes via Device IDs with cross-accepted folder shares.
3. **Folder alignment & conflicts:** Resolved pending share approvals, mismatched folder IDs, and duplicate entries, then refined `.stignore` rules and verified `Up to Date` status with test notes.
4. **Multi-device rollout:** Extended pairing to mobile and secondary systems after taking a local backup copy first, confirming permissions and MagicDNS/DNS behavior.

## Current Status & Next Steps

> [!NOTE]
> Core multi-device synchronization is operational over Tailscale with `.stignore` rules in place.

* [ ] **Conflict cleanup:** Archive or remove leftover `.sync-conflict` files from initial testing.
* [ ] **Layered backups:** Pair Syncthing with Proxmox snapshots/backups so accidental deletions or bad edits do not propagate unrecoverably.
* [x] **Policy hardening:** Review GUI authentication settings, folder versioning, and tailnet ACLs as new devices join.
