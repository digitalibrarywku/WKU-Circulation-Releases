<div align="center">
  <h1>WKU Circulation System</h1>
  <p><strong>Wolkite University Library Circulation Desktop Application for Koha &amp; PostgreSQL</strong></p>

  <p>
    <a href="https://github.com/digitalibrarywku/WKU-Circulation-Releases/releases/tag/v3.2.0"><img src="https://img.shields.io/badge/Version-3.2.0-152C4E?style=flat-square" alt="Version 3.2.0" /></a>
    <img src="https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20Ubuntu%20x64-176847?style=flat-square" alt="Platforms" />
    <img src="https://img.shields.io/badge/Electron-45.2-47848F?style=flat-square" alt="Electron 45.2" />
    <img src="https://img.shields.io/badge/React-19.2-149ECA?style=flat-square" alt="React 19.2" />
    <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square" alt="TypeScript 5.9" />
    <img src="https://img.shields.io/badge/Express-5.1-333333?style=flat-square" alt="Express 5.1" />
    <img src="https://img.shields.io/badge/PostgreSQL-Backend-336791?style=flat-square" alt="PostgreSQL" />
  </p>
</div>

---

## Table of Contents

1. [Overview](#1-overview)
2. [Download Latest Release (v3.2.0)](#2-download-latest-release-v320)
3. [Windows Installation](#3-windows-installation)
4. [Ubuntu Linux Installation](#4-ubuntu-linux-installation)
5. [Environment Configuration (`.env`)](#5-environment-configuration-env)
6. [User Roles & Koha Permissions](#6-user-roles--koha-permissions)
7. [Key Features](#7-key-features)
8. [Architecture & Security](#8-architecture--security)
9. [Troubleshooting](#9-troubleshooting)
10. [Support](#10-support)

---

## 1. Overview

**WKU Circulation System** is the official cross-platform desktop client for **Wolkite University Library** circulation desks. It provides a fast, keyboard- and barcode-scanner-first interface connected to the live **Koha** server while using a dedicated **PostgreSQL** database for application roles, preferences, transaction logs, student identification requests, and append-only audit trails.

> **This repository hosts official compiled desktop installers only.** Do not download GitHub auto-generated source archives for installation.

---

## 2. Download Latest Release (v3.2.0)

[**Open WKU Circulation v3.2.0 Release Page →**](https://github.com/digitalibrarywku/WKU-Circulation-Releases/releases/tag/v3.2.0)

| Platform | Package | Filename | SHA-256 |
| :--- | :--- | :--- | :--- |
| Windows (x64) | Installer *(Recommended)* | `WKU-Circulation-3.2.0-x64.exe` | `4fda0a05554dc3b40d3bdde40fb1a4f089e391d4e44db011d5c268d0dcf2d70f` |
| Windows (x64) | Portable | `WKU-Circulation-3.2.0-x64-portable.exe` | `25ab6947cc130ce6a109a303bdfe9d5bc51dec869294d220769448f17f6bd522` |
| Ubuntu Linux (x64) | `.deb` *(Recommended)* | `WKU-Circulation-3.2.0-Ubuntu-26.04.deb` | `ed05749b27653b5bea9ac33eceb760d8467e538e831af76a3f41a48f5faab14a` |
| Ubuntu Linux (x64) | AppImage | `WKU-Circulation-3.2.0-Ubuntu-26.04-x86_64.AppImage` | `5b9c4ae829cb4333a45411853eecd1dec627eae0d683abcd2d0e2dd04c9b0d07` |

Also attached: `WKU-Circulation-3.2.0-x64.exe.blockmap`, `latest.yml`, `latest-linux.yml`, and `SHA256SUMS.txt`.

- [Browse all previous releases](https://github.com/digitalibrarywku/WKU-Circulation-Releases/releases)
- **Upgrading:** Existing installation settings, `.env` configuration, and PostgreSQL data are preserved when upgrading.

---

## 3. Windows Installation

**Requirements:** Windows 10 or Windows 11 (x64) with network access to your PostgreSQL and Koha servers.

1. Download **`WKU-Circulation-3.2.0-x64.exe`** (or the portable `.exe`) and **`SHA256SUMS.txt`** from the release page.
2. Verify the SHA-256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\WKU-Circulation-3.2.0-x64.exe -Algorithm SHA256
   ```
3. Run **`WKU-Circulation-3.2.0-x64.exe`** and complete the setup wizard.
4. Launch **WKU Circulation** from the Start Menu or Desktop shortcut.
5. Sign in with your Koha staff account and confirm the top-bar indicator shows **Online**.

---

## 4. Ubuntu Linux Installation

**Requirements:** Ubuntu 26.04 LTS (x64 / `amd64`) or compatible Debian desktop with GTK 3, `libnss3`, `libsecret-1-0`, and PolicyKit (`pkexec`) for `.deb` in-app updates.

### Option A: `.deb` Package (Recommended)
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
sudo apt install ./WKU-Circulation-3.2.0-Ubuntu-26.04.deb
wku-circulation
```

### Option B: Portable `.AppImage`
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
chmod +x WKU-Circulation-3.2.0-Ubuntu-26.04-x86_64.AppImage
./WKU-Circulation-3.2.0-Ubuntu-26.04-x86_64.AppImage
```

For startup diagnostics on Ubuntu, run:
```bash
wku-circulation --diagnose
```

---

## 5. Environment Configuration (`.env`)

The desktop installer does **not** automatically configure PostgreSQL or Koha. Configure a private `.env` file using safe placeholders (never share or commit real passwords or OAuth secrets):

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
notepad .env
```

**Ubuntu / Linux:**
```bash
cp .env.example .env
nano .env
```

### Safe Example Configuration
```env
# PostgreSQL application database
DB_PROFILE=main
DB_HOST=db.example.internal
DB_PORT=5432
DB_NAME=koha_circulation
DB_USER=circulation_app
DB_PASSWORD=CHANGE_ME

# Koha server URL (no trailing slash)
KOHA_BASE_URL=http://koha.example.internal:8080

# Session & cookie settings
# COOKIE_SECURE=false   # Only when using plain HTTP on internal LAN
```

> **Alternative:** You can set `DATABASE_URL=postgresql://circulation_app:CHANGE_ME@db.example.internal:5432/koha_circulation` instead of discrete `DB_*` fields.

---

## 6. User Roles & Koha Permissions

Application roles are managed in PostgreSQL (`app_roles`) separately from Koha patron categories:

| App Role | Code | Primary Access | Required Koha `member-flags.pl` Permissions |
| :--- | :--- | :--- | :--- |
| **Superadmin** | `superadmin` | Full system, Users, Settings, Maintenance, Reports | `catalogue` + `circulate_remaining_permissions` |
| **Circulation Staff** | `stuloan` | Checkout (1-item limit), Check-in, Active Loans (assigned team), Lookup, Student ID intake, own Reports | `catalogue` + `circulate_remaining_permissions` |
| **Book Store** | `book_store` | Checkout, Check-in, Active Loans, Lookup, Student ID intake, Reports | `catalogue` + `circulate_remaining_permissions` |
| **Library Operations** | `library_operations` | Active Loans, Lookup, Student ID Requests, combined Book Store + Circulation Staff Reports | Optional for Koha UI only (app uses backend OAuth) |

---

## 7. Key Features

- **Checkout (`/checkout`):** Patron-first workflow, exact barcode entry (no autocomplete/normalization), live loan-allowance check, 1-item limit for `stuloan`, and verified Koha checkout confirmation.
- **Check-in (`/checkin`):** High-speed exact barcode scanning with queued continuous scans, compact 3-stage tracker (**Scanning**, **Checking In**, **Completed**), automatic receiving-library detection, and holding-library review warnings with real branch names.
- **Lookup (`/lookup`):** Patron, catalog, and item search with patron photos and initials fallback.
- **Active Loans (`/loans`):** Branch/team-scoped loans, on-demand renewal eligibility, safe renewals, and CSV/PDF export.
- **Student Identification:** 4-field intake by Circulation Staff & Book Store; Superadmin/Library Operations review, Koha registration, and Superadmin selective delete.
- **Reports (`/reports`):** Addis Ababa date-bounded analytics, role/branch/staff attribution, and PDF/CSV exports.
- **Database Maintenance (`/settings`):** Live table counts, **Clear by Custom Date** with backend preview & confirmation, and protected append-only `maintenance_log`.
- **Offline Forms (`/offline-forms`):** Printable A4 Landscape blank Checkout and Check-in registers.
- **Desktop UX:** Custom title bar, minimal 5-item system tray menu, custom right-click **Cut / Copy / Paste / Select All** menu, **English (`EN`) / Amharic (`አማርኛ`)**, **Light / Dark / System** themes, and sound preferences.

---

## 8. Architecture & Security

```mermaid
flowchart TD
    A[Electron Desktop Application] --> B[React Renderer]
    B --> C[Local Express Backend]
    C --> D[Koha REST / Staff Session]
    C --> E[PostgreSQL Application Database]
```

- The React renderer is sandboxed and communicates only with the local Express backend.
- **Koha** remains the authoritative source of truth for patrons, items, and circulation transactions.
- **PostgreSQL** stores application-specific roles, preferences, transaction logs, student identification requests, and append-only audit/maintenance logs.
- Credentials, OAuth secrets, and Koha session cookies stay strictly backend-side.

---

## 9. Troubleshooting

| Issue | Resolution |
| :--- | :--- |
| **Checkout says `Koha staff session could not be established`** | Log into `<KOHA_BASE_URL>/cgi-bin/koha/mainpage.pl` in a browser and confirm the account has **`catalogue`** and **`circulate_remaining_permissions`** in Koha (`member-flags.pl`). |
| **Ubuntu sandbox / launch error** | Install the `.deb` via `sudo apt install ./WKU-Circulation-3.2.0-Ubuntu-26.04.deb` or run `chmod +x` on the `.AppImage`. Check `~/.config/WKU Circulation/logs/startup.log`. |
| **PostgreSQL unavailable** | Confirm PostgreSQL is running, check `.env` credentials, and retry. |
| **Koha unreachable** | Verify `KOHA_BASE_URL`, OAuth configuration, and LAN connectivity. Use **Offline Forms** (`/offline-forms`) during outages. |

---

## 10. Support

- **Maintainer:** Wolkite University Library (`digitalibrary@wku.edu.et`)
- **Releases:** [`digitalibrarywku/WKU-Circulation-Releases`](https://github.com/digitalibrarywku/WKU-Circulation-Releases/releases)
