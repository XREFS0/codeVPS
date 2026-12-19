<div align="center">

# CodeSandbox + VPS + Pterodactyl Panel Setup

**Complete guide and command reference for deploying a VPS-style environment inside CodeSandbox and installing Pterodactyl Panel with Wings.**

[![CodeSandbox](https://img.shields.io/badge/CodeSandbox-151515?style=for-the-badge&logo=codesandbox&logoColor=white)](https://codesandbox.io/)
[![Pterodactyl](https://img.shields.io/badge/Pterodactyl-0E46A3?style=for-the-badge&logo=pterodactyl&logoColor=white)](https://pterodactyl.io/)
[![Linux](https://img.shields.io/badge/Ubuntu%20%2F%20Debian-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white)](https://www.openssl.org/)

</div>

> [!WARNING]
> **Educational Use Only:** CodeSandbox is a cloud development environment and does not officially provide a permanent VPS. Availability and uptime depend entirely on CodeSandbox's terms and policies.

---

## 📑 Table of Contents

- [1. Keep CodeSandbox Active](#-1-keep-codesandbox-active)
- [2. Create the VPS Environment](#-2-create-the-vps-environment)
- [3. Install Pterodactyl Panel](#-3-install-pterodactyl-panel)
- [4. Generate a Self-Signed SSL Certificate](#-4-generate-a-self-signed-ssl-certificate)
- [5. Configure Wings SSL](#-5-configure-wings-ssl)
- [6. Access Your Panel](#-6-access-your-panel)
- [7. Troubleshooting](#-7-troubleshooting)

---

## 🔄 1. Keep CodeSandbox Active

Choose **one** of the following methods to prevent your CodeSandbox instance from sleeping due to inactivity.

### Option A: Cron Job

1. Open the crontab editor:

   ```bash
   crontab -e
   ```

2. Add the following line to ping your sandbox every 5 minutes:

   ```cron
   */5 * * * * curl -fsSL https://YOUR-CODESANDBOX-URL >/dev/null 2>&1
   ```

3. Save and exit the editor.

### Option B: Google Apps Script

1. Create a new project in [Google Apps Script](https://script.google.com/).
2. Paste the following function:

   ```javascript
   function keepAlive() {
     UrlFetchApp.fetch("https://YOUR-CODESANDBOX-URL");
   }
   ```

3. Go to **Triggers** and create a **Time-driven** trigger to run `keepAlive` every **5 minutes**.

---

## 🖥️ 2. Create the VPS Environment

Update your package list, install QEMU dependencies, and run the VPS setup script:

```bash
sudo apt update && sudo apt install -y qemu-system-x86 qemu-utils && bash <(curl -s https://ptero.nobitahost.in/)
```

> [!NOTE]
> This script automatically prepares the virtualized VPS environment and installs all required base packages.

---

## ⚙️ 3. Install Pterodactyl Panel

Launch the official community installer:

```bash
bash <(curl -s https://pterodactyl-installer.se)
```

When prompted, choose one of the following installation modes:

- `0) Install Panel` — Installs the web panel only.
- `2) Install Panel + Wings` — Installs both the panel and the Wings daemon.

Follow the interactive prompts and provide:

| Configuration Field | Description |
| :--- | :--- |
| **Domain** | Your panel FQDN or server IP |
| **Database Details** | Database name, username, and password |
| **Admin Username** | Initial administrator username |
| **Admin Email** | Administrator email address |
| **Password** | Strong password for the admin account |
| **Timezone** | Your preferred server timezone |

---

## 🔒 4. Generate a Self-Signed SSL Certificate

1. Create and navigate to the certificates directory:

   ```bash
   mkdir -p /etc/certs
   cd /etc/certs
   ```

2. Generate a 4096-bit RSA self-signed certificate valid for 10 years:

   ```bash
   openssl req -new -newkey rsa:4096 -days 3650 -nodes -x509 \
     -subj "/C=NA/ST=NA/L=NA/O=NA/CN=Generic SSL Certificate" \
     -keyout privkey.pem \
     -out fullchain.pem
   ```

3. Verify the generated certificate files:

   - **Certificate:** `/etc/certs/fullchain.pem`
   - **Private Key:** `/etc/certs/privkey.pem`

---

## 🛡️ 5. Configure Wings SSL

1. Open the Wings configuration file:

   ```bash
   nano /etc/pterodactyl/config.yml
   ```

2. Update the `ssl` block with your certificate paths:

   ```yaml
   ssl:
     enabled: true
     cert: /etc/certs/fullchain.pem
     key: /etc/certs/privkey.pem
   ```

3. Save the file, then restart and enable the Wings service:

   ```bash
   systemctl restart wings
   systemctl enable wings
   ```

---

## 🌐 6. Access Your Panel

Open your browser and navigate to your configured address:

- **With Domain:** `https://YOUR-DOMAIN`
- **With IP:** `http://YOUR-SERVER-IP`

Sign in using the administrator credentials created during [Step 3](#-3-install-pterodactyl-panel).

---

## 🛠️ 7. Troubleshooting

### Restart Panel Services

```bash
systemctl restart nginx
systemctl restart mariadb
systemctl restart redis-server
systemctl restart php*-fpm
```

### Restart Wings Daemon

```bash
systemctl restart wings
```

### Inspect Live Logs

- **Wings Logs:**

  ```bash
  journalctl -u wings -f
  ```

- **Panel Logs:**

  ```bash
  tail -f /var/www/pterodactyl/storage/logs/laravel.log
  ```
