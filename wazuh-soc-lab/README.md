# Wazuh 5.0 SOC Lab — Self-Hosted All-in-One Deployment

## TL;DR

Deployed a self-hosted **Wazuh 5.0** all-in-one instance (Indexer, Manager, Dashboard) on a Proxmox VM over a private **Tailscale** tailnet, tuned JVM heap memory for a 6 GB RAM budget, and enrolled an initial Linux endpoint (`<workstation>`) for hands-on Blue Team/SOC practice (FIM, log analysis, vulnerability detection, and alerting).

## Architecture & Stack

* **Hypervisor:** Proxmox VE on a refurbished mini PC (16 GB RAM, 512 GB NVMe)
* **Overlay Network:** Tailscale (no router port forwarding; management and agent traffic stay inside the private tailnet)
* **SOC VM (`wazuh-srv`):** Ubuntu Server LTS, 4 vCPU, 6 GB RAM, 60 GB virtual disk (LVM), OpenSSH
* **Enrolled Endpoint (`<workstation>`):** Linux workstation connected over Tailscale with `wazuh-agent` active

## Key Decisions & Trade-offs

* **All-in-one VM vs. multi-node cluster:** Kept Indexer, Manager, and Dashboard on a single host to match lab hardware constraints while keeping operational overhead low.
* **JVM heap tuning:** Reduced the Indexer heap from the default half-RAM sizing to `2g` (`-Xms2g -Xmx2g`) so Manager, Dashboard, and OS headroom remain stable on 6 GB RAM.
* **No LUKS full-disk encryption on the VM:** Omitted interactive boot passphrases so the VM can reboot unattended after maintenance.
* **Time synchronization:** Set timezone  and verified NTP/clock sync to avoid TLS validation issues and skewed event timestamps.

## Installation & Configuration Summary

1. **VM provisioning:** Allocated 4 vCPU, 6 GB RAM, 60 GB disk, enabled OpenSSH, skipped unnecessary snaps and Ubuntu Pro.
2. **Tailscale & OS prep:** Joined the node to the tailnet and configured system timezone (`timedatectl set-timezone`).
3. **Assisted installation (single-host adaptation):**
   * Configured `config.yml` with all three components pointing to the VM's Tailscale IP.
   * Generated CA files, certificates, and credentials (`wazuh-install-files.tar` and `wazuh-ca/`).
   * Installed and tuned **Wazuh Indexer** (`-Xms2g -Xmx2g`), then initialized the single-node cluster.
   * Installed **Wazuh Manager** and **Wazuh Dashboard** sequentially.
1. **First enrollment:** Accessed the Dashboard over HTTPS via the VM's Tailscale address and verified `<workstation>` (`100.x.x.x`) reached `active` status.

## Current Status & Next Steps

> [!NOTE]
> Base SOC pipeline is operational end-to-end (Indexer → Manager → Dashboard → active agent over Tailscale).

* [ ] **Key hygiene:** Harden certificate and key storage.
* [ ] **Alerting validation:** Trigger controlled FIM edits and failed auth/SSH events to verify detections and rule tuning.
* [ ] **Log retention:** Configure an Index State Management (ISM) policy (target 20–30 days) to prevent disk exhaustion on 60 GB.
* [ ] **Fleet expansion:** Gradually enroll remaining lab nodes.
