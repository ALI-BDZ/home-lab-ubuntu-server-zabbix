# Home Lab — Ubuntu Server & Zabbix

Notes from my home lab: an **Ubuntu Server 24.04.5 LTS** VM on VirtualBox (NAT + Host-only networking) running a **Zabbix 7.4** stack on MariaDB + Apache.

## Notes

- [Phase 1 — Ubuntu Server VM, VirtualBox Adapters & Netplan](notes/phase-1-ubuntu-server-vm-network-setup.md)
- [Phase 2 — Zabbix 7.4 Stack on MariaDB](notes/phase-2-zabbix-mariadb-stack-setup.md)

**Result:** VM `ubuntu-server` with Adapter 1 on NAT (`enp0s3` → `10.0.2.15/24`) and Adapter 2 on Host-only (`enp0s8` → `192.168.56.10/24`, static via Netplan). Zabbix 7.4.17 server, agent2 and web frontend run on MariaDB 10.11, reachable at `http://192.168.56.10/zabbix`.

![Phase 1: enp0s8 UP with 192.168.56.10/24](images/phase-1/07-ip-a-host-only-up.png)

## Repo layout

```text
notes/phase-1-ubuntu-server-vm-network-setup.md  # Phase 1: VM, adapters, Netplan, SSH, snapshot
notes/phase-2-zabbix-mariadb-stack-setup.md      # Phase 2: Zabbix 7.4 stack on MariaDB
images/phase-1/                                  # Phase 1 screenshots
images/phase-2/                                  # Phase 2 screenshots
```

`.obsidian/` is local Obsidian config and is ignored by Git.
