---
title: "Home Lab — Phase 1: Ubuntu Server VM, VirtualBox Adapters & Netplan"
date: 2026-12-22
tags:
  - homelab
  - ubuntu-server
  - virtualbox
  - netplan
---

# Home Lab — Phase 1: Ubuntu Server VM, VirtualBox Adapters & Netplan

## 1. VirtualBox + Ubuntu Server

Installed **Oracle VirtualBox** (type 2 hypervisor) on Windows to run the VM on top of the host machine. Downloaded **Ubuntu Server 24.04.5 LTS** (*Noble Numbat*) — server edition has no GUI, terminal only. VM name: `ubuntu-server`, user: `linux`.

## 2. First login, update & tools

The login banner showed **45 pending updates** and a newer 26.04.1 LTS release. We stay on 24.04 LTS.

![Ubuntu Server first login banner](../images/phase-1/01-ubuntu-first-login.png)

Update and upgrade first:

```bash
sudo apt update && sudo apt upgrade -y
```

Baseline packages to install:

- **Remote access & transfers:** `openssh-server`, `curl`, `wget`, `ca-certificates`
- **Networking & DNS diagnostics:** `iproute2`, `dnsutils`, `net-tools`, `mtr-tiny`
- **Monitoring & system inspection:** `htop`, `tmux`, `unzip`, `gnupg`, `lsb-release`

```bash
sudo apt install -y openssh-server curl wget ca-certificates \
  iproute2 dnsutils net-tools mtr-tiny \
  htop tmux unzip gnupg lsb-release
```

Check the system version:

```bash
lsb_release -a
```

![lsb_release -a output: Ubuntu 24.04.5 LTS, noble](../images/phase-1/02-lsb-release-ubuntu-24-04.png)

*Ubuntu 24.04.5 LTS, release `24.04`, codename `noble`. "No LSB modules are available." is harmless.*

## 3. Network adapters

```bash
ip a
```

At first there was only **Adapter 1: NAT** (`enp0s3`, `10.0.2.15/24` via DHCP). That gives internet access, so we add a second **Host-only** adapter for a private host ↔ VM network.

**Adapter 1 — NAT:**

![VirtualBox Adapter 1 attached to NAT](../images/phase-1/03-virtualbox-adapter-1-nat.png)

**Adapter 2 — Host-only Adapter → `VirtualBox Host-Only Ethernet Adapter`:**

![VirtualBox Adapter 2 attached to Host-only Adapter](../images/phase-1/04-virtualbox-adapter-2-host-only.png)

After booting the VM again, `ip a` shows the new interface `enp0s8` (MAC `08:00:27:7f:20:6c`) is **DOWN** with no IP:

![ip a showing enp0s8 DOWN with no IPv4 address](../images/phase-1/05-ip-a-host-only-down.png)

## 4. Netplan — configure the host-only interface

Ubuntu Server uses **Netplan** (YAML files in `/etc/netplan/`, applied by `systemd-networkd`). Create `/etc/netplan/60-hostonly.yaml`:

```bash
sudo nano /etc/netplan/60-hostonly.yaml
```

![nano editing /etc/netplan/60-hostonly.yaml](../images/phase-1/06-netplan-hostonly-yaml.png)

*The screenshot shows `dhcp4: false` twice by mistake. Use the clean config below.*

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      match:
        macaddress: '08:00:27:7f:20:6c'
      set-name: enp0s8
      dhcp4: false
      addresses:
        - 192.168.56.10/24
```

- `match: macaddress` + `set-name` bind the config to Adapter 2's MAC and name it `enp0s8`.
- `dhcp4: false` → static address `192.168.56.10/24` on the default host-only network `192.168.56.0/24`.
- No gateway here, so internet traffic still goes through NAT (`enp0s3`).

Permissions:

```bash
sudo chown root:root /etc/netplan/60-hostonly.yaml
sudo chmod 600 /etc/netplan/60-hostonly.yaml
```

`root:root` = owner and group are `root`. `600` = owner read + write (4+2), group and others no permissions (0). Netplan warns if the file is accessible by others.

Validate, then apply:

```bash
sudo netplan generate
sudo netplan try
```

`netplan generate` validates and renders the config without applying it. `netplan try` applies it for 120 s — press **Enter** to keep it, otherwise it rolls back automatically. `sudo netplan apply` applies immediately.

## 5. Verify

Inside Ubuntu:

```bash
ip a
```

![ip a showing enp0s8 UP with 192.168.56.10/24](../images/phase-1/07-ip-a-host-only-up.png)

*`enp0s8` is UP with `192.168.56.10/24`; `enp0s3` still has the NAT address `10.0.2.15/24`.*

From Windows PowerShell:

```powershell
ping 192.168.56.10
```

![Windows PowerShell ping to 192.168.56.10: 4 replies, 0% loss](../images/phase-1/08-ping-from-windows-host.png)

*4 sent, 4 received, 0% loss — the host reaches the VM over the host-only network.*

## 6. SSH

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

`systemctl` is how we enable services on our system.

Now we connect from Windows to test SSH:

![SSH connection from Windows to the Ubuntu server](../images/phase-1/09-ssh-connection.png)

*Successfully connected to the server over SSH from Windows.*

## 7. Clean snapshot

Before installing Zabbix, take a snapshot of the powered-off VM as `clean-ubuntu-install` — a clean Ubuntu Server baseline for cloning and rollback.

![VirtualBox snapshot manager showing the clean-ubuntu-install snapshot](../images/phase-1/10-virtualbox-snapshot-clean-ubuntu-install.png)

*VM powered off; snapshot `clean-ubuntu-install` taken before Phase 2.*
