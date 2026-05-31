# 🚀 Installation

This page covers a standard browser-based installation of DCS Statistics Dashboard.

---

## 📋 Requirements

### 🖥️ Web Server

- PHP 7.4 or newer
- PHP cURL extension
- PHP ZIP extension for update and backup features
- Apache, Nginx, IIS, XAMPP, shared hosting, or compatible PHP hosting
- Write access for the dashboard runtime data folders

### 🤖 DCSServerBot

- DCSServerBot with REST API enabled
- Network access from the web server to the DCSServerBot API host and port
- Optional but recommended: DCSServerBot API key

---

## ✨ Fresh Install

1. Download the latest dashboard release from GitHub.
2. Upload or copy the `dcs-stats/` folder to your web server.
3. Open the dashboard in your browser.
4. If no configuration exists, the installer should open automatically.
5. Choose the site language.
6. Create the first admin account. This becomes the main **Air Boss** account.
7. Enter your site name and basic settings.
8. Enter your DCSServerBot API host and port.
9. Test the API connection.
10. Save and open the dashboard.

---

## ⚙️ Admin Panel URL

After installation, the admin panel is available at:

```text
/dcs-stats/site-config/
```

If your install is at the web root, use:

```text
/site-config/
```

---

## 🧪 XAMPP Notes

Typical local install path:

```text
C:\xampp\htdocs\dcs-stats
```

Typical local browser URL:

```text
http://localhost/dcs-stats/
```

If the installer does not appear on a fresh install, check that runtime config files have not already been copied into:

```text
dcs-stats/site-config/data/
```

---

## 🐳 Docker Notes

Docker files are currently kept at the repository root for compatibility.

For now, follow the Docker section in the main `README.md`. Docker may be reworked in a future release.

---

## ✅ Fresh Install Defaults

On a fresh install, frontend features should be enabled by default.

User choices should then be preserved during updates.
