# Home Lab — Ubuntu Server & Zabbix

Notes from my home lab: an **Ubuntu Server 24.04 LTS** VM on VirtualBox, built as the base for a **Zabbix** monitoring server.

## Notes

| Phase | Note | Status |
| --- | --- | --- |
| 1 | [Ubuntu Server VM & Host-Only Network](notes/phase-1-lab-setup.md) | Done |
| 2 | Zabbix monitoring server | Planned |

**Phase 1 result:** VM `ubuntu-server` running Ubuntu Server 24.04.5 LTS, with Adapter 1 on NAT (`enp0s3` → `10.0.2.15/24`) and Adapter 2 on Host-only (`enp0s8` → `192.168.56.10/24`, static via Netplan). The Windows host can ping `192.168.56.10`.

![Phase 1: enp0s8 UP with 192.168.56.10/24](images/phase-1/07-ip-a-host-only-up.png)

## Repo layout

```text
notes/phase-1-lab-setup.md   # Phase 1 write-up
images/phase-1/              # Screenshots
```

`.obsidian/` is local Obsidian config and is ignored by Git.
