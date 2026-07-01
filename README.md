# SafeLine WAF Home Lab — SQL Injection Detection & Blocking

A home lab project demonstrating how a reverse-proxy Web Application Firewall (WAF) detects and blocks SQL injection. Covers deploying a vulnerable app on Ubuntu, attacking it directly from Kali Linux with no protection in place, then deploying SafeLine WAF in front of it and repeating the same attack to compare outcomes.

---

## 📑 Table of Contents

- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
  * [1. VirtualBox & VM Provisioning](#1-virtualbox--vm-provisioning)
  * [2. Ubuntu Server Configuration](#2-ubuntu-server-configuration)
  * [3. DNS Resolution](#3-dns-resolution)
  * [4. Baseline SQL Injection Attack — No WAF](#4-baseline-sql-injection-attack--no-waf)
  * [5. Creating a Self-Signed SSL Certificate](#5-creating-a-self-signed-ssl-certificate)
  * [6. Installing and Configuring SafeLine WAF](#6-installing-and-configuring-safeline-waf)
  * [7. Repeat Attack — WAF Blocks It](#7-repeat-attack--waf-blocks-it)
  * [8. Advanced SafeLine Configurations](#8-advanced-safeline-configurations)
- [Verifying the Setup](#verifying-the-setup)
- [Resources](#resources)

---

## Overview

SafeLine is an open-source, Nginx-based WAF that sits as a reverse proxy in front of a web application, inspecting traffic and blocking malicious requests before they reach the backend. This lab builds a small vulnerable environment from scratch to practice:

- Deploying and exploiting a vulnerable web app (DVWA)
- Reverse-proxy WAF deployment, TLS certificate management, and application onboarding
- Rule-based traffic filtering (SQLi signatures, HTTP flood protection, IP deny rules)
- A direct, evidence-based before/after comparison of the same attack with and without a WAF in place

---

## Lab Architecture

```
   ┌──────────────────────────────┐
   │        Kali Linux VM         │
   │          (Attacker)          │
   └───────────────┬───────────────┘
                    │
          Bridged Network Adapter
                    │
   ┌───────────────┴───────────────┐
   │         Ubuntu Server VM       │
   │  ┌───────────────────────────┐ │
   │  │      SafeLine WAF         │ │
   │  │  (reverse proxy, :443)    │ │
   │  └─────────────┬─────────────┘ │
   │                │ forwards to    │
   │  ┌─────────────┴─────────────┐ │
   │  │   Apache + PHP + MySQL    │ │
   │  │      DVWA (:8080)         │ │
   │  └───────────────────────────┘ │
   └───────────────────────────────┘

Kali  ──HTTP/HTTPS──▶  SafeLine WAF  ──reverse proxy──▶  DVWA (Apache/MySQL)
```

| Component | Host | Role |
|---|---|---|
| Kali Linux | VirtualBox VM | Launches SQL injection attacks |
| SafeLine WAF | Ubuntu Server VM | Reverse proxy — inspects and filters traffic |
| DVWA | Ubuntu Server VM (Apache + MySQL) | Intentionally vulnerable target application |

> **Network:** Both VMs use a **Bridged Adapter** so they behave as independent hosts on the same LAN.

---

## Prerequisites

- Host machine with at least 8 GB RAM and 50 GB free disk space
- Internet connection for downloading software and updates
- Basic Linux command line familiarity
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Kali Linux ISO](https://www.kali.org/get-kali)
- [Ubuntu Server 22.04 LTS ISO](https://ubuntu.com/download/server)

---

## Setup

### 1. VirtualBox & VM Provisioning

**Install VirtualBox** on the host machine, optionally including the Extension Pack for USB 2.0/3.0 support.

**Create the Kali Linux VM:**
- Type: Linux, Version: Debian (64-bit)
- Memory: 2 GB minimum
- Disk: ~20 GB, dynamically allocated
- Attach the Kali ISO and complete the graphical installer

**Create the Ubuntu Server VM:**
- Type: Linux, Version: Ubuntu (64-bit)
- Memory: 2 GB minimum
- Disk: ~20 GB, dynamically allocated
- Attach the Ubuntu Server ISO and complete the installer
- OpenSSH server can optionally be installed for remote access

**Enable Bridged Networking** on both VMs (Settings → Network → Attached to: Bridged Adapter) so they appear on the same LAN as the host and each other.

---

### 2. Ubuntu Server Configuration

**System updates and base packages:**

```bash
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y net-tools openssl
```

**LAMP stack:**

```bash
sudo apt-get install -y apache2 php php-mysql mysql-server
sudo mysql_secure_installation
```

**Clone and configure DVWA:**

```bash
cd /var/www/html
sudo apt-get install -y git      # if not already installed
sudo git clone https://github.com/digininja/DVWA.git
sudo chown -R www-data:www-data DVWA
sudo chmod -R 755 DVWA
```

![DVWA Cloned and Permissions Set](screenshots/01-dvwa-clone-install.png)

Update `DVWA/config/config.inc.php`:

```php
$DBMS = 'MySQL';
$db   = 'dvwa';
$user = 'dvwa_user';
$pass = 'p@ssw0rd';
$host = 'localhost';
```

Create the database and user in MySQL:

```bash
sudo mysql -u root -p
CREATE DATABASE dvwa;
CREATE USER 'dvwa_user'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL ON dvwa.* TO 'dvwa_user'@'localhost';
FLUSH PRIVILEGES;
exit;
```

Initialize the database by navigating to `http://<ubuntu-ip>/DVWA/setup.php` and clicking **Create/Reset Database**.

**Move DVWA to port 8080** (frees port 80 for SafeLine later):

```bash
sudo nano /etc/apache2/ports.conf
# Listen 80  →  Listen 8080

sudo nano /etc/apache2/sites-available/000-default.conf
# <VirtualHost *:80>  →  <VirtualHost *:8080>

sudo systemctl restart apache2
```

DVWA is now reachable at `http://<ubuntu-ip>:8080/DVWA`.

**Add custom values to the DVWA database** — a dedicated table with sample credentials, used as a clear target for the SQL injection demo:

```bash
sudo mysql -u root -p
USE dvwa;

CREATE TABLE test_users (
    id INT NOT NULL AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL,
    password VARCHAR(50) NOT NULL,
    PRIMARY KEY (id)
);

INSERT INTO test_users (username, password) VALUES
('alice', 'alice123'),
('bob', 'bob123'),
('admin', 'admin123');
exit;
```

![Custom Test Data Added to DVWA Database](screenshots/02-dvwa-custom-values.png)

---

### 3. DNS Resolution

Add a local hostname entry on the Ubuntu server (and Kali, if resolving by hostname there too):

```bash
sudo nano /etc/hosts
# <ubuntu-ip>   dvwa.local
```

![/etc/hosts Configured with dvwa.local](screenshots/03-dns-hosts-file.png)

DVWA is now reachable at `http://dvwa.local:8080/DVWA` from any host that resolves the entry.

---

### 4. Baseline SQL Injection Attack — No WAF

Before introducing any protection, the goal is to confirm DVWA is genuinely exploitable and establish a baseline result to compare against later.

Log in to DVWA at `http://dvwa.local:8080/DVWA` (default credentials: `admin` / `password`):

![DVWA Homepage After Login](screenshots/04-dvwa-homepage.png)

From the sidebar, go to **DVWA Security** and set the security level to **Low**, then navigate to **SQL Injection** and enter the classic authentication-bypass payload:

```
admin' OR '1'='1
```

![SQL Injection Payload Entered](screenshots/05-sqli-payload-entered.png)

Click **Submit**. With no WAF in front of the application, the payload executes successfully and dumps every matching record from the database:

![SQL Injection Succeeding — Full Data Dump](screenshots/06-sqli-dump-success.png)

**Result:** the injection succeeds — the query returns all five users, including the custom `test_users` entries, with no valid credentials required.

---

### 5. Creating a Self-Signed SSL Certificate

Generate a certificate on Ubuntu to enable HTTPS between SafeLine and the browser:

```bash
sudo mkdir -p /etc/ssl/dvwa
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/dvwa/dvwa.key \
  -out /etc/ssl/dvwa/dvwa.crt \
  -subj "/C=US/ST=State/L=City/O=HomeLab/CN=dvwa.local"

ls -l /etc/ssl/dvwa/
```

![Self-Signed SSL Certificate Generated](screenshots/07-ssl-cert-generated.png)

---

### 6. Installing and Configuring SafeLine WAF

**Automatic deployment** — run the installer on the Ubuntu server:

```bash
bash -c "$(curl -fsSLk https://waf.chaitin.com/release/latest/manager.sh)" -- --en
```

Select `1` at the prompt to install:

![SafeLine Install Script Launched](screenshots/08-safeline-install-start.png)

Installation pulls the required container images and completes in a few minutes. On completion, SafeLine prints the generated admin username, password, and the management panel URL (default port `9443`) — save these:

![SafeLine Installation Complete With Generated Credentials](screenshots/09-safeline-install-complete.png)

Navigate to the management panel URL (`https://<ubuntu-ip>:9443`) and log in with the credentials above to land on the Statistics dashboard:

![SafeLine WAF Dashboard](screenshots/10-safeline-dashboard.png)

**Import the self-signed certificate** — in the SafeLine console, go to the SSL Certificates section and upload:

- Certificate File: `/etc/ssl/dvwa/dvwa.crt`
- Key File: `/etc/ssl/dvwa/dvwa.key`

**Onboard the DVWA application** — add a new application in SafeLine with:

- Domain: `dvwa.local` (or `www.dvwa.local`)
- Listening Port: `443` only (HTTPS) — port 80 removed
- SSL Certificate: the imported certificate above
- Mode: Reverse Proxy
- Upstream: `http://<ubuntu-ip>:8080`

![DVWA Onboarded as a Protected Application in SafeLine](screenshots/11-safeline-app-onboarded.png)

---

### 7. Repeat Attack — WAF Blocks It

With SafeLine now sitting in front of DVWA, browse to `https://dvwa.local` and submit the **identical** payload used in the baseline attack:

```
admin' OR '1'='1
```

SafeLine identifies the request as malicious and blocks it before it ever reaches DVWA:

![SQL Injection Blocked by SafeLine WAF](screenshots/12-sqli-blocked.png)

**Result:** the same payload that returned a full data dump in Section 4 is now rejected outright, with SafeLine serving an "Access Forbidden" response instead of forwarding the request to the backend.

---

### 8. Advanced SafeLine Configurations

**HTTP Flood Defense** — enable rate-limiting under the WAF policy, set a requests-per-second threshold and a ban duration, and validate it by sending a burst of requests from Kali using a load-testing tool such as `ab` or `siege`.

**Authentication Sign-In** — enable SafeLine's auth gateway for the DVWA application so the WAF itself prompts for credentials before any traffic is forwarded to the backend.

**Custom Deny Rules** — identify the Kali VM's IP address and add a deny rule matching that source IP with action **Block**, then confirm from Kali that requests to `https://dvwa.local` are rejected.

---

## Verifying the Setup

- DVWA is reachable and exploitable directly on port `8080` with no WAF in the traffic path (Section 4).
- The identical SQL injection payload sent through `https://dvwa.local` (via SafeLine) is blocked outright (Section 7).
- SafeLine's dashboard confirms the DVWA application is onboarded with the imported certificate and reverse proxy configuration active.

---

## Resources

- [SafeLine WAF](https://waf.chaitin.com/)
- [DVWA – Damn Vulnerable Web App](https://github.com/digininja/DVWA)
- [VirtualBox Download](https://www.virtualbox.org/wiki/Downloads)
- [Ubuntu Server Download](https://ubuntu.com/download/server)
- [Kali Linux Download](https://www.kali.org/get-kali)

---

*Built in an isolated home lab network for educational purposes. No systems outside this environment were tested.*
