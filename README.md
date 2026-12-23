# Home Lab — Ubuntu Server & Zabbix

Notes from my home lab: an **Ubuntu Server 24.04.5 LTS** VM on VirtualBox (NAT + Host-only networking) running a **Zabbix 7.4** stack on MariaDB + Apache.

## Notes

- [Phase 1 — Ubuntu Server VM, VirtualBox Adapters & Netplan](notes/phase-1-ubuntu-server-vm-network-setup.md)
- [Phase 2 — Zabbix 7.4 Stack on MariaDB](notes/phase-2-zabbix-mariadb-stack-setup.md)

**Result:** VM `ubuntu-server` with Adapter 1 on NAT (`enp0s3` → `10.0.2.15/24`) and Adapter 2 on Host-only (`enp0s8` → `192.168.56.10/24`, static via Netplan). Zabbix 7.4.17 server, agent2 and web frontend run on MariaDB 10.11, reachable at `http://192.168.56.10/zabbix`.

![Phase 1: enp0s8 UP with 192.168.56.10/24](images/phase-1/07-ip-a-host-only-up.png)

## How the pieces fit together

The VM uses two VirtualBox adapters because they do different jobs. Adapter 1 is attached to NAT and gets `10.0.2.15/24` by DHCP, which gives the guest outbound internet access for package installs. Adapter 2 is attached to the Host-only network and gets a static address, `192.168.56.10/24`, so the Windows host can reach the VM for SSH and the Zabbix web interface without exposing those services to the LAN.

The Host-only interface is configured in `/etc/netplan/60-hostonly.yaml` with `renderer: networkd`, a MAC match for Adapter 2, `dhcp4: false` and the static address. The file is owned by `root:root` with mode `600`. It has no gateway on purpose, so outbound traffic continues to use the NAT interface.

Zabbix is split across four services:

| Component | Role |
|-----------|------|
| `mariadb` | Stores the Zabbix configuration, history and trends in the `zabbix` database |
| `zabbix-server` | Polls and receives monitoring data, evaluates triggers and writes to MariaDB |
| `zabbix-agent2` | Collects host metrics from the Ubuntu server for the Zabbix server |
| `apache2` + `zabbix-frontend-php` | Serves the web dashboard at `http://192.168.56.10/zabbix` |

The setup was checked at each layer: `ip a` shows both interfaces with the expected addresses, `ping 192.168.56.10` from Windows returns replies, SSH from Windows succeeds, `systemctl status mariadb` shows the service enabled and running, and the Zabbix dashboard lists the `Zabbix server` host as available. The detailed commands and screenshots for each step are in the phase notes.

## Repo layout

```text
notes/phase-1-ubuntu-server-vm-network-setup.md  # Phase 1: VM, adapters, Netplan, SSH, snapshot
notes/phase-2-zabbix-mariadb-stack-setup.md      # Phase 2: Zabbix 7.4 stack on MariaDB
images/phase-1/                                  # Phase 1 screenshots
images/phase-2/                                  # Phase 2 screenshots
```

`.obsidian/` is local Obsidian config and is ignored by Git.
