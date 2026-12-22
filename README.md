# Home Lab — Ubuntu Server & Zabbix

Practical notes from building a home lab from scratch on **Oracle VirtualBox**: an **Ubuntu Server 24.04 LTS** virtual machine set up as the foundation for a **Zabbix** monitoring server.

*Phase 1 result — the host-only interface `enp0s8` is up with `192.168.56.10/24`:*

![Phase 1 result: enp0s8 up with static address 192.168.56.10/24](images/phase-1/07-ip-a-host-only-up.png)

## Lab notes

| Phase | Topic | Status | Notes |
| :---: | --- | :---: | --- |
| 1 | VirtualBox VM, Ubuntu Server 24.04 LTS, NAT + Host-only networking with Netplan | ✅ Completed | [Phase 1 — Ubuntu Server VM & Host-Only Network](notes/phase-1-lab-setup.md) |
| 2 | Zabbix monitoring server deployment | 🚧 Planned | — |

## Phase 1 at a glance

| Component | Value |
| --- | --- |
| Hypervisor | Oracle VirtualBox on Windows |
| VM | `ubuntu-server` — Ubuntu Server 24.04.5 LTS (*Noble Numbat*), CLI only |
| Adapter 1 — NAT | `enp0s3` → `10.0.2.15/24` via DHCP (internet access) |
| Adapter 2 — Host-only | `enp0s8` → `192.168.56.10/24` static via Netplan |
| Verified | Windows host `ping 192.168.56.10` → 4/4 replies, 0% loss |

👉 **[Read the full Phase 1 notes](notes/phase-1-lab-setup.md)** — VM setup, system updates, baseline tools, NAT + host-only design, Netplan configuration, permissions, and connectivity verification, with 8 annotated screenshots.

## Repository layout

```text
.
├── README.md                     # Lab overview and index (this file)
├── notes/
│   └── phase-1-lab-setup.md      # Phase 1 full write-up
└── images/
    └── phase-1/                  # Screenshots used in the Phase 1 note
```

> The local `.obsidian/` folder holds Obsidian settings and is excluded from Git via `.gitignore`. Notes use standard Markdown with GitHub-compatible relative image paths, so they render on GitHub and in Obsidian.

## Roadmap

- [x] **Phase 1** — Create the Ubuntu Server VM and configure NAT + Host-only networking
- [ ] **Phase 2** — Deploy Zabbix and start monitoring the lab
- [ ] **Phase 3** — (to be defined)
