# HomeLab Vulnerability Assessment — Nessus Essentials

## TL;DR

Ran an internal network vulnerability assessment against a **Proxmox VE** hypervisor and a **Syncthing** LXC container prior to onboarding new workloads, combining unauthenticated and credentialed **Nessus Essentials** scans with `ss -tulpn` exposure checks to separate vulnerability findings from access-policy decisions.

## Architecture & Scope

* **Targets:** Proxmox VE node and Syncthing LXC container on the local lab network
* **Scanner:** Nessus Essentials deployed on a separate LAN client to mirror realistic internal scanning
* **Pre-scan hygiene:** Took an LXC snapshot/backup (`vzdump`) before testing; kept safe checks enabled since the hypervisor host cannot be snapshotted directly

## Key Decisions & Trade-offs

* **Unauthenticated vs. credentialed scan:** Executed an *Advanced Scan* (TCP 1–65535, SYN discovery, web app scanning enabled) first without credentials, then repeated with a temporary SSH user (`sudo`) to verify whether local checks changed the picture.
* **Exposure vs. vulnerability:** Treated Nessus as a baseline check rather than a complete security verdict, pairing it with `ss -tulpn` to catch unnecessary services or overly broad LAN bindings.
* **Self-signed TLS & expected flags:** Classified self-signed management certificates and IP forwarding as expected in a private Proxmox + overlay-VPN lab rather than immediate blockers.

## Assessment & Findings Summary

1. **Scan 1 (unauthenticated, LAN):** Completed in ~14 minutes after fixing an initial template mismatch (*Advanced Scan* instead of *Advanced Dynamic Scan*) and removing a redundant URL target already covered by port scanning.
2. **Service & port verification:** Cross-checked listening sockets with `ss -tulpn`, flagging unused `rpcbind`, LAN-exposed Syncthing GUI access, and pending hypervisor/kernel updates.
3. **Scan 2 (credentialed SSH):** Re-ran with a temporary account and thorough checks; results matched the baseline, leaving confirmation of `Credentialed checks: yes` in *Scan Information* before cleanup.
4. **Key takeaway:** Nessus measures known vulnerabilities, not overall exposure—access boundaries and service minimization still require manual verification.

## Current Status & Next Steps

> [!NOTE]
> Baseline scans completed with no Critical or High findings reported; remediation and verification items remain tracked.

* [x] **Credential cleanup:** Confirm `Credentialed checks` status in the scan report and remove the temporary SSH account.
* [ ] **Patching & service hygiene:** Apply pending hypervisor/kernel updates, disable unused `rpcbind`, and restrict the Syncthing management UI to the Tailscale interface.
* [ ] **Re-validation:** Re-run targeted checks after onboarding new applications or data workloads.
