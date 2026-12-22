---
title: "Phase 1 — Ubuntu Server VM & Host-Only Network"
date: 2026-12-22
tags:
  - homelab
  - ubuntu-server
  - virtualbox
  - netplan
  - networking
  - zabbix
phase: 1
status: completed
---

# Phase 1 — Ubuntu Server VM & Host-Only Network

> [!IMPORTANT]
> **Goal.** Build the foundation of the home lab: an **Ubuntu Server 24.04 LTS** virtual machine on **Oracle VirtualBox**, with two network interfaces — **NAT** for internet access and **Host-only** for a private Windows host ↔ VM network. This server will later host the **Zabbix** monitoring platform.

## Lab inventory

| Item | Details |
| --- | --- |
| Host machine | Windows (commands run from Windows PowerShell) |
| Hypervisor | Oracle VirtualBox |
| VM name | `ubuntu-server` |
| Guest OS | Ubuntu Server 24.04.5 LTS (*Noble Numbat*), kernel `6.8.0-163-generic` x86_64 |
| Login user | `linux` |
| VM disk usage | 8.1% of 39.07 GB (shown in the login banner) |

## Lab architecture

```mermaid
flowchart LR
    Internet((Internet))

    subgraph HOST[Windows Host]
        NAT["VirtualBox NAT<br/>10.0.2.0/24 - gateway 10.0.2.2"]
        HO["VirtualBox Host-Only Ethernet Adapter<br/>192.168.56.1/24"]
    end

    subgraph VM[Ubuntu Server VM - ubuntu-server]
        E3["enp0s3 - Adapter 1<br/>10.0.2.15/24 (DHCP)"]
        E8["enp0s8 - Adapter 2<br/>192.168.56.10/24 (static)"]
    end

    Internet --- NAT
    NAT --- E3
    HO --- E8
```

| Adapter | VirtualBox mode | Interface in Ubuntu | IPv4 address | Assignment | Purpose |
| --- | --- | --- | --- | --- | --- |
| Adapter 1 | NAT | `enp0s3` | `10.0.2.15/24` | DHCP (VirtualBox NAT) | Outbound internet: updates, package installs |
| Adapter 2 | Host-only Adapter | `enp0s8` | `192.168.56.10/24` | Static (Netplan) | Private Windows host ↔ VM network |

> [!NOTE]
> **Terminology.** VirtualBox calls them **network adapters**; inside Linux each one appears as a **network interface** (`enp0s3`, `enp0s8`). `enp0s8` is a predictable interface name derived from its PCI bus/slot position (`en` = Ethernet, `p0` = bus 0, `s8` = slot 8).

---

## Step 1 — Create the VM and install Ubuntu Server

1. Installed **Oracle VirtualBox** on the Windows host. VirtualBox is a **type 2 (hosted) hypervisor**: it runs the guest operating system as a virtual machine on top of Windows.
2. Downloaded the **Ubuntu Server 24.04 LTS** ISO. The Server edition has no desktop GUI — it is a minimal, terminal-only system, which is lighter and better suited for running services such as Zabbix.
3. Created a VM named `ubuntu-server`, attached the ISO, and completed the installation.
4. Booted the VM and logged in as `linux`. By default, VirtualBox attaches **Adapter 1 as NAT**, which gives the VM internet access for updates and package installation.

---

## Step 2 — Update the system and install baseline tools

After the first login, the login banner (MOTD) reported **45 pending updates** and offered the newer **26.04.1 LTS** release. The same screenshot also captured my first mistakes with Linux network commands:

![Ubuntu Server login banner and failed ipconfig / ifconfig attempts](../images/phase-1/01-ubuntu-login-net-tools-missing.png)

*Figure 1 — First login. Windows-style `ipconfig` and legacy `ifconfig` both fail on a fresh Ubuntu Server; the last line also contains a typo: `apt instaall` instead of `apt install`.*

What the errors teach us:

- **`ipconfig`** is a **Windows** command; it does not exist on Linux.
- **`ifconfig`** belongs to the legacy **`net-tools`** package. Modern Ubuntu does not install it by default — the current replacement is **`ip`** from the **`iproute2`** package, which is already installed. That is why `ip a` works immediately, with no extra packages.
- The install attempt was misspelled (`instaall`). The correct command is `sudo apt install net-tools` — but we only need `net-tools` if we specifically want the old `ifconfig`/`netstat` tools.

> [!WARNING]
> **Stay on Ubuntu 24.04 LTS for this lab.** The banner advertises the newer **26.04.1 LTS** release. Moving to it requires a release upgrade (`sudo do-release-upgrade`), which `apt upgrade` does **not** perform. This lab stays on **24.04.5 LTS**.

### 2.1 Update and upgrade

```bash
sudo apt update && sudo apt upgrade -y
```

- `apt update` refreshes the local package index from the repositories.
- `apt upgrade -y` installs newer versions of already-installed packages and automatically answers "yes" to the confirmation prompt.
- It does **not** remove packages or upgrade to a new Ubuntu release.

### 2.2 Baseline system packages

| Category | Packages | Why we install them |
| --- | --- | --- |
| Remote access & file transfer | `openssh-server`, `curl`, `wget`, `ca-certificates` | SSH server for remote administration; HTTP/HTTPS download tools; trusted root CA certificates for HTTPS |
| Networking & DNS diagnostics | `iproute2`, `dnsutils`, `net-tools`, `mtr-tiny` | Modern `ip` / `ss` tools; `dig` and `nslookup`; legacy `ifconfig` / `netstat`; `mtr` combines ping and traceroute |
| Monitoring & system inspection | `htop`, `tmux`, `unzip`, `gnupg`, `lsb-release` | Interactive process viewer; terminal multiplexer that keeps sessions alive over SSH; ZIP extractor; GPG for verifying signed repositories; `lsb_release` for distro information |

Install them all in one step:

```bash
sudo apt install -y openssh-server curl wget ca-certificates \
  iproute2 dnsutils net-tools mtr-tiny \
  htop tmux unzip gnupg lsb-release
```

> [!TIP]
> **`iproute2` is already installed.** Ubuntu Server ships with `iproute2`, so `ip a` works before running the install command. It is listed above only to keep the toolset documented and reproducible.

### 2.3 Verify the OS release

```bash
lsb_release -a
```

![lsb_release -a showing Ubuntu 24.04.5 LTS, release 24.04, codename noble](../images/phase-1/02-lsb-release-ubuntu-24-04.png)

*Figure 2 — OS release check: Ubuntu 24.04.5 LTS, release `24.04`, codename `noble`. The line `No LSB modules are available.` comes from the minimal server install and is harmless.*

An alternative that does not depend on `lsb-release`:

```bash
cat /etc/os-release
```

---

## Step 3 — Network design: NAT + Host-only

After installation the VM had only **one** adapter: the default **NAT** adapter. It provides outbound internet access, but it does not give a convenient private path from the Windows host to the VM. For a home lab we want **both**:

- **NAT** — internet access for updates, package installs, and downloading Zabbix.
- **Host-only** — an isolated virtual network shared only by the Windows host and the VM. No internet route; ideal for host ↔ VM administration and, later, reaching the Zabbix web interface and agents by a stable private IP.

VirtualBox's default host-only network is `192.168.56.0/24`. The Windows side uses `192.168.56.1/24`, and we assign the VM a static address that stays outside the automatic DHCP range: **`192.168.56.10/24`**.

### 3.1 Adapter 1 — NAT (existing)

![VirtualBox network settings for Adapter 1 attached to NAT](../images/phase-1/03-virtualbox-adapter-1-nat.png)

*Figure 3 — Adapter 1 is attached to `NAT` with the Intel PRO/1000 MT Desktop virtual NIC. Its MAC address `08:00:27:88:2D:C7` is the interface Ubuntu sees as `enp0s3`.*

### 3.2 Adapter 2 — Host-only (new)

With the VM powered off, open **VM Settings → Network → Adapter 2**, enable it, and attach it to **Host-only Adapter**:

| VirtualBox setting | Value |
| --- | --- |
| Enable Network Adapter | ✅ checked |
| Attached to | `Host-only Adapter` |
| Name | `VirtualBox Host-Only Ethernet Adapter` |
| Adapter Type | Intel PRO/1000 MT Desktop (`82540EM`) |
| MAC Address | `08:00:27:7F:20:6C` |

![VirtualBox network settings for Adapter 2 attached to Host-only Adapter](../images/phase-1/04-virtualbox-adapter-2-host-only.png)

*Figure 4 — Adapter 2 is attached to the `VirtualBox Host-Only Ethernet Adapter`. Note the MAC address `08:00:27:7F:20:6C`; we will match the Linux interface to this hardware address in Netplan.*

---

## Step 4 — Inspect the new interface before configuring it

After starting the VM, list all network interfaces inside Ubuntu:

```bash
ip a
```

![ip a output showing enp0s3 with NAT address and enp0s8 DOWN with no IP](../images/phase-1/05-ip-a-host-only-down.png)

*Figure 5 — After adding Adapter 2, `ip a` shows a new interface `enp0s8` with MAC `08:00:27:7f:20:6c` — but its state is `DOWN` and it has no IPv4 address.*

What the output tells us:

- `enp0s3` still has `10.0.2.15/24` from VirtualBox's NAT DHCP server — the internet side is untouched.
- `enp0s8` now exists and its MAC address `08:00:27:7f:20:6c` matches Adapter 2 in VirtualBox. The virtual NIC is detected, but it is **down and unconfigured**.
- This is expected: VirtualBox connected the virtual hardware, but Ubuntu has no configuration yet telling it which IP address to assign. The next step is a static Netplan configuration.

---

## Step 5 — Configure the host-only interface with Netplan

**Netplan** is Ubuntu's declarative network configuration layer. It reads YAML files from `/etc/netplan/` in **lexicographical order** (higher-numbered files are read later), then hands the result to a renderer. On Ubuntu Server the renderer is **`systemd-networkd`**.

The installer's existing configuration (for example `50-cloud-init.yaml`) already handles the NAT interface. We add a separate file, `/etc/netplan/60-hostonly.yaml`, that targets **only** `enp0s8` by its MAC address, so `enp0s3` and NAT keep working as before.

Open the file with root privileges:

```bash
sudo nano /etc/netplan/60-hostonly.yaml
```

![nano editing /etc/netplan/60-hostonly.yaml showing the host-only network config](../images/phase-1/06-netplan-hostonly-yaml.png)

*Figure 6 — Editing `/etc/netplan/60-hostonly.yaml` in `nano` (save with `Ctrl+O`, then `Enter`; exit with `Ctrl+X`). The screenshot shows `dhcp4: false` typed twice — a duplicate YAML key. It happened to apply, but duplicate keys are bad YAML practice and some parsers reject them. The clean version is below.*

The corrected configuration:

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

| Key | What it does here |
| --- | --- |
| `version: 2` | Current Netplan configuration format version |
| `renderer: networkd` | Render the configuration for `systemd-networkd`, Ubuntu Server's network backend |
| `ethernets:` → `enp0s8:` | Configuration block for this Ethernet interface |
| `match: macaddress:` | Select the NIC by its hardware address `08:00:27:7f:20:6c`, regardless of its current name. Quoting keeps the colon-separated value a plain YAML string |
| `set-name: enp0s8` | Assign the interface the name `enp0s8` |
| `dhcp4: false` | Disable DHCPv4; the address is configured statically |
| `addresses: 192.168.56.10/24` | Static IPv4 address with a `/24` prefix (`255.255.255.0`, usable hosts `.1`–`.254`) |

> [!NOTE]
> **No gateway on purpose.** `enp0s8` has no gateway or default route in this file, so it adds no default route. Internet traffic continues to use NAT on `enp0s3` (`10.0.2.15/24`), while the host-only adapter is used only for the private `192.168.56.0/24` network.

> [!WARNING]
> **YAML rules to remember.** Use **spaces**, never tabs, and indent consistently (2 spaces per level). Do not repeat a key at the same level — that is why the second `dhcp4: false` from Figure 6 was removed.

### 5.1 Lock down file permissions

```bash
sudo chown root:root /etc/netplan/60-hostonly.yaml
sudo chmod 600 /etc/netplan/60-hostonly.yaml
```

- `root:root` means the **owner** is `root` and the **group** is `root`.
- `600` is an octal permission mode: **owner** `6` = read (4) + write (2); **group** `0` = no permissions; **others** `0` = no permissions. The file still belongs to the `root` group — its members simply get no access.
- Netplan requires its config files to be readable only by the owner (otherwise it warns or refuses to use them), which is why `600` matters here. The `chown` is usually redundant for a file created with `sudo nano`, but it makes ownership explicit.

### 5.2 Validate and apply

```bash
sudo netplan generate
```

- `netplan generate` parses the YAML and renders the backend configuration for `systemd-networkd`. It validates the syntax but does **not** apply anything to the running system.

```bash
sudo netplan try
```

- `netplan try` applies the new configuration **temporarily** (120 seconds by default) so you can confirm nothing broke. Press **Enter** to keep it; if you do not confirm, or you lose your connection, the change is **rolled back automatically**. At the VirtualBox console, press Enter to accept.
- If you are confident and want an immediate, non-interactive apply, `sudo netplan apply` does the same thing without the rollback timer.

---

## Step 6 — Verify the host-only network

### 6.1 From inside Ubuntu

```bash
ip a
```

![ip a output showing enp0s8 UP with static address 192.168.56.10/24](../images/phase-1/07-ip-a-host-only-up.png)

*Figure 7 — After accepting the Netplan configuration, `enp0s8` is `UP` with the static address `192.168.56.10/24`. A link-local IPv6 address is generated automatically.*

- `state UP` (with `LOWER_UP`) means the interface is administratively up and the virtual link to VirtualBox is active.
- `inet 192.168.56.10/24 brd 192.168.56.255 scope global enp0s8` is the static IPv4 address and the broadcast address of the `/24` subnet.
- The MAC address still matches Adapter 2: `08:00:27:7f:20:6c`.
- The `inet6 fe80::...` line is an automatically generated link-local IPv6 address; we do not need to configure it for this lab.
- `enp0s3` keeps its NAT address `10.0.2.15/24` via DHCP.

> [!TIP]
> **Shorter checks.** `ip -br a` prints one compact line per interface. To check only the host-only interface: `ip a show enp0s8`.

### 6.2 From the Windows host

```powershell
ping 192.168.56.10
```

![Windows PowerShell ping to 192.168.56.10 with 4 replies and 0% loss](../images/phase-1/08-ping-from-windows-host.png)

*Figure 8 — Connectivity test from the Windows host: 4 packets sent, 4 received, 0% loss, TTL 64.*

> [!IMPORTANT]
> **Result.** The Windows host can reach the VM at **`192.168.56.10`** over the host-only network. Together with the NAT adapter (for internet) and the static Netplan configuration, the network foundation for the lab is complete.

---

## What I learned in Phase 1

- **VirtualBox is a type 2 hypervisor.** It runs a guest OS (Ubuntu Server 24.04.5 LTS) as a virtual machine on top of the Windows host.
- **Adapters vs. interfaces.** A VirtualBox *adapter* is virtual hardware; inside Ubuntu it appears as a *network interface* (`enp0s3`, `enp0s8`). Matching by MAC address in Netplan ties the config to the right adapter reliably.
- **NAT vs. Host-only.** NAT gives the VM outbound internet through the host; Host-only creates an isolated private network for host ↔ VM traffic. A lab server usually needs both.
- **Use the right network tool.** On Linux, `ip a` (`iproute2`) is the modern tool. `ifconfig` is the legacy `net-tools` command, and `ipconfig` is Windows-only.
- **Netplan basics.** YAML in `/etc/netplan/`, spaces not tabs, no duplicate keys. `netplan generate` validates and renders; `netplan try` applies with automatic rollback; `netplan apply` applies immediately.
- **Permissions on Netplan files.** `root:root` + `chmod 600`: owner `root` gets read/write; group and others get no access.
- **Always verify at both ends.** `ip a` showed state `UP` + address inside the VM, and `ping` from Windows confirmed real connectivity.

## Phase 1 checklist

- [x] Install Oracle VirtualBox on the Windows host
- [x] Create VM `ubuntu-server` and install Ubuntu Server 24.04.5 LTS (no GUI)
- [x] Document system update/upgrade and the baseline package toolset
- [x] Keep Adapter 1 on NAT (`enp0s3` → `10.0.2.15/24` by DHCP)
- [x] Add Adapter 2 as Host-only Adapter (`enp0s8`, MAC `08:00:27:7f:20:6c`)
- [x] Create `/etc/netplan/60-hostonly.yaml` with static `192.168.56.10/24`
- [x] Secure the Netplan file (`root:root`, mode `600`)
- [x] Validate and apply with `sudo netplan generate` and `sudo netplan try`
- [x] Confirm `enp0s8` is `UP` with `192.168.56.10/24`
- [x] Ping `192.168.56.10` from Windows: 4/4 replies, 0% loss
- [ ] **Phase 2 — Deploy and configure Zabbix** (next)

## Next up — Phase 2

With the VM reachable at its stable host-only address, the next phase is deploying **Zabbix** (an open-source monitoring platform) on `ubuntu-server`. Once `openssh-server` is installed and running, remote administration from Windows can use:

```powershell
ssh linux@192.168.56.10
```
