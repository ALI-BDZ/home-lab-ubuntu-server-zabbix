---
title: "Home Lab — Phase 2: Zabbix 7.4 Stack on MariaDB"
date: 2026-12-23
tags:
  - homelab
  - zabbix
  - mariadb
  - ubuntu-server
---

# Home Lab — Phase 2: Zabbix 7.4 Stack on MariaDB

*Working over SSH from Windows — the VirtualBox TTY is hard to read.*

## 1. Add the Zabbix 7.4 repository

```bash
sudo apt install ./zabbix-release_latest+ubuntu24.04_all.deb
```

![apt installing the zabbix-release repository package](../images/phase-2/01-zabbix-release-repo-install.png)

This installs only the `zabbix-release` repo config that APT needs — Zabbix itself is not installed yet.

Verify the repo:

```bash
apt policy zabbix-server-mysql
```

![apt policy showing Zabbix 7.4 candidate from repo.zabbix.com](../images/phase-2/02-apt-policy-zabbix-server-mysql.png)

*`Installed: (none)`, candidate `1:7.4.17-1+ubuntu24.04` from `repo.zabbix.com` 7.4 stable (`noble`).*

## 2. Install the stack

```bash
sudo apt update
sudo apt install mariadb-server zabbix-server-mysql zabbix-frontend-php \
  zabbix-apache-conf zabbix-sql-scripts zabbix-agent2
```

| Package | Purpose |
|---|---|
| `mariadb-server` | Database that stores Zabbix data. |
| `zabbix-server-mysql` | Main Zabbix monitoring engine; uses MySQL-compatible databases such as MariaDB. |
| `zabbix-frontend-php` | Web dashboard. |
| `zabbix-apache-conf` | Configures Apache to serve the dashboard. |
| `zabbix-sql-scripts` | SQL scripts to create the Zabbix database schema. |
| `zabbix-agent2` | Collects monitoring data from the Ubuntu server. |

## 3. MariaDB: database and user

Enable and start MariaDB, then check it:

```bash
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

![mariadb.service enabled and active (running)](../images/phase-2/03-mariadb-service-enabled-running.png)

*`mariadb.service` enabled and active (running) — MariaDB 10.11.14.*

Open the MariaDB monitor and create the database, user and grant:

```bash
sudo mariadb
```

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
exit
```

![MariaDB monitor creating the zabbix database, user and grant](../images/phase-2/04-mariadb-create-db-user-grant.png)

*`zabbix` database created with `utf8mb4` / `utf8mb4_bin`; the screenshot uses the lab-only password `zabix`.*

## 4. Import the Zabbix schema

```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

![Importing the Zabbix server SQL schema into the zabbix database](../images/phase-2/05-import-zabbix-schema.png)

*`zcat` decompresses the schema script and pipes it into the `zabbix` database as user `zabbix`; `-p` with no value prompts for the password.*

## 5. Configure Zabbix server

```bash
cd /etc/zabbix
sudo nano zabbix_server.conf
```

![Editing /etc/zabbix/zabbix_server.conf with nano](../images/phase-2/06-zabbix-server-conf-edit.png)

Set the DB user and password:

```ini
DBUser=zabbix
DBPassword=<password>
```

![DBUser and DBPassword set in zabbix_server.conf](../images/phase-2/07-zabbix-server-conf-dbuser-dbpassword.png)

*`DBUser=zabbix` and `DBPassword` match the MariaDB user. The password is stored in plain text in `zabbix_server.conf`.*

## 6. Start Zabbix services

```bash
sudo systemctl enable --now zabbix-server zabbix-agent2 apache2
```

*`zabbix-server` (monitoring engine), `zabbix-agent2` (agent) and `apache2` (web frontend) are enabled and started.*

## 7. Web frontend setup

Open `http://192.168.56.10/zabbix/setup.php`:

![Zabbix 7.4 setup wizard welcome page](../images/phase-2/08-zabbix-web-setup-welcome.png)

Configure the DB connection:

![Zabbix setup wizard: DB connection settings](../images/phase-2/09-zabbix-web-setup-db-connection.png)

- **Database type:** `MySQL` — MariaDB is MySQL-compatible.
- **Database host:** `localhost` — connects through the local Unix socket.
- **Database port:** `0` means default port (`3306` for MySQL/MariaDB). With `localhost` the socket is used, so the port is ignored.
- **Database name / user:** `zabbix` / `zabbix`.
- **Store credentials in Plain text:** the wizard writes the DB credentials to `/etc/zabbix/web/zabbix.conf.php` in plain text. Anyone who can read that file (e.g. an attacker with web/PHP access) gets the DB password. HashiCorp Vault / CyberArk Vault avoid storing them in plain text.

Finish the wizard (Settings → Pre-installation summary → Install).

## 8. Result

![Zabbix 7.4.17 dashboard with Zabbix server available](../images/phase-2/10-zabbix-dashboard.png)

*Web interface at `http://192.168.56.10/zabbix` — Zabbix 7.4.17 server running, host `Zabbix server` available.*
