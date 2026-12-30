# Projects Writeups — HomeLab & Infrastructure

A collection of technical writeups, architectural decisions, trade-offs, and troubleshooting logs from my HomeLab projects (virtualization, overlay VPN networking, multi-device sync, vulnerability assessment, and blue team/SOC).

> **Note for recruiters & hiring managers:** Each folder contains a concise summary, the tech stack used, design trade-offs, and real issues resolved during implementation. Future CTF writeups will be kept in a separate repository to keep this portfolio focused.

## Projects Index

| Project | Status | Focus | Highlights |
| :--- | :--- | :--- | :--- |
| [Wazuh 5.0 SOC Lab](./wazuh-soc-lab/README.md) | Active Lab | All-in-one SIEM/XDR on VM, JVM heap tuning, Tailscale agents, FIM & retention | Single-node deployment on Proxmox, alerting tests, and ISM roadmap |
| [Obsidian + Syncthing Sync](./obsidian-syncthing-sync/README.md) | Operational | Multi-device sync over Tailscale, conflict handling (`.stignore`) | Dedicated Proxmox LXC, desktop/server/mobile sync workflows |
| [HomeLab Vulnerability Assessment (Nessus)](./nessus-assessment/README.md) | Completed | Internal unauthenticated & credentialed scans, `ss` exposure checks | Baseline scan on Proxmox & Syncthing LXC, remediation tracking |

## Repository Structure

```text
projects-writeups/
├── README.md
├── wazuh-soc-lab/
│   └── README.md
├── obsidian-syncthing-sync/
│   └── README.md
└── nessus-assessment/
    └── README.md
```

Documentation and writeups: CC BY 4.0 (attribution required).

Code snippets and example configuration files: MIT License (see LICENSE).
