<div align="center">
  <img src="public/logo.png" alt="WKU Circulation Logo" width="96" height="96" />
  <h1>WKU Circulation</h1>
  <p><strong>Wolkite University Library Circulation Desktop Client for Koha &amp; PostgreSQL</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-0.2.4-176847?style=flat-square" alt="Version 0.2.4" />
    <img src="https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20Ubuntu%20Linux%20x64-0f5132?style=flat-square" alt="Platforms" />
    <img src="https://img.shields.io/badge/Electron-45.2-47848F?style=flat-square" alt="Electron 45.2" />
    <img src="https://img.shields.io/badge/React-19.2-149ECA?style=flat-square" alt="React 19.2" />
    <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square" alt="TypeScript 5.9" />
    <img src="https://img.shields.io/badge/Express-5.1-333333?style=flat-square" alt="Express 5.1" />
    <img src="https://img.shields.io/badge/PostgreSQL-Backend-336791?style=flat-square" alt="PostgreSQL" />
  </p>
</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Key Features](#2-key-features)
3. [Screenshots](#3-screenshots)
4. [Technology Stack](#4-technology-stack)
5. [System Requirements](#5-system-requirements)
6. [Windows Installation](#6-windows-installation)
7. [Ubuntu/Linux Installation](#7-ubuntulinux-installation)
8. [How to Use the Application](#8-how-to-use-the-application)
9. [Login and User Roles](#9-login-and-user-roles)
10. [Koha Integration](#10-koha-integration)
11. [Database and Backend Architecture](#11-database-and-backend-architecture)
12. [Application Updates](#12-application-updates)
13. [Uninstallation](#13-uninstallation)
14. [Troubleshooting](#14-troubleshooting)
15. [Security and Data Protection](#15-security-and-data-protection)
16. [Development and Build Instructions](#16-development-and-build-instructions)
17. [Project Structure](#17-project-structure)
18. [License and Credits](#18-license-and-credits)

---

## 1. Project Overview

**WKU Circulation** is a cross-platform desktop application built for **Wolkite University Library** circulation desks. It provides a fast, keyboard-first circulation interface over the live **Koha REST API** while using a dedicated **PostgreSQL** database for application roles, preferences, local circulation tracking, and an append-only audit log.

Every Koha operation is mediated by the local Express backend on behalf of the signed-in staff member, preserving Koha as the authoritative source of truth for patrons, bibliographic items, active loans, and branch metadata.

---

## 2. Key Features

| Area | Capabilities |
| :--- | :--- |
| **Circulation Desk** | Keyboard- and barcode-scanner-first **Checkout** (`/checkout`), **Check-in** (`/checkin`), and **Renewal** workflows with automatic scan-field focus return. |
| **Lookup** | Search Koha **Patrons** (card number, borrower ID, name), **Catalog** (title, author, ISBN), and **Items** (barcode, title, item number). |
| **Active Loans** | View branch-scoped active and overdue loans, filter by branch or status, renew eligible loans, and export loan lists. |
| **Reports Dashboard** | Historical audit metrics, live Koha loan/overdue snapshots, semantic activity charts, sortable/paginated activity tables, and **PDF / CSV** exports. |
| **Role & User Management** | Superadmin management of `stuloan` and `superadmin` role assignments, branch scopes, and Koha account verification. |
| **Offline Forms** | Generate printable/offline circulation forms (`/offline-forms`) when desk connectivity is interrupted. |
| **Localization & Accessibility** | Full **English (`EN`)** and **Amharic (`አማርኛ`)** UI with bundled Ethiopic fonts, **Light / Dark / System** themes, accent themes, **Compact / Default / Large** density, zoom controls, and `prefers-reduced-motion` support. |
| **Cross-Platform Desktop** | Frameless custom title bar, secure OS-backed session persistence, and platform-aware automatic updates from GitHub Releases. |

---

## 3. Screenshots

The official product artwork is stored in [`public/logo.png`](public/logo.png) and [`public/logo.ico`](public/logo.ico). Standalone application UI screenshots are not bundled in the source repository.

---

## 4. Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Shell** | Electron `45.2`, `electron-builder` `26`, OS-native secret storage (`DPAPI` on Windows, `libsecret` on Linux) |
| **Frontend** | React `19.2`, TypeScript `5.9`, Vite, Tailwind CSS `4.1`, TanStack React Query, React Router `7`, Lucide Icons |
| **Backend API** | Node.js (`>=22.18.0`), Express `5.1`, Zod `4.1`, Helmet, PDFKit, `pg` |
| **Database** | PostgreSQL (app-only roles, user preferences, transaction log, remembered sessions, and audit log) |
| **Testing & Quality** | Vitest `4.0`, Supertest, Playwright, ESLint `9`, custom comment/contrast checks |

---

## 5. System Requirements

### End-User Desktop
- **Windows:** Windows 10 or Windows 11 (x64)
- **Ubuntu Linux:** Ubuntu 26.04 LTS (x64 / `amd64`) or compatible Debian-based desktop with GTK 3, `libnss3`, `libsecret-1-0`, and PolicyKit (`pkexec`) for `.deb` in-app upgrades
- **Network & Services:** Access to the configured PostgreSQL database and Koha server (LAN or hosted)

### Development & Packaging
- **Node.js:** `>= 22.18.0`
- **npm:** `>= 10.0.0` (for strict workspace engine checks on the development host)
- **PostgreSQL:** Running instance for local development and tests

---

## 6. Windows Installation

Official Windows installers are published on the [GitHub Releases](https://github.com/digitalibrarywku/WKU-Circulation-Releases/releases/tag/v0.2.4) page.

> **Important:** Download only the Windows `.exe` artifacts below on Windows. Do not use `.deb`, `.AppImage`, or GitHub's auto-generated source archives for installation.

### Standard Installer (Recommended)

1. Download **`WKU-Circulation-0.2.4-x64.exe`** (and optionally `SHA256SUMS.txt`) from the release page.
2. Verify the SHA-256 checksum (PowerShell):
   ```powershell
   Get-FileHash .\WKU-Circulation-0.2.4-x64.exe -Algorithm SHA256
   ```
3. Run **`WKU-Circulation-0.2.4-x64.exe`** and follow the WKU Circulation setup wizard (choose installation directory, Start Menu, and Desktop shortcut options).
4. Launch **WKU Circulation** from the Start Menu or Desktop shortcut and sign in with your library staff credentials.

### Portable Executable

A standalone portable build **`WKU-Circulation-0.2.4-x64-portable.exe`** is also published for environments where installation is not desired. Download and run it directly without modifying system directories.

---

## 7. Ubuntu/Linux Installation

Official Ubuntu x64 packages are published on the [GitHub Releases](https://github.com/digitalibrarywku/WKU-Circulation-Releases/releases/tag/v0.2.4) page.

> **Important:** Use `.deb` or `.AppImage` on Ubuntu. Never attempt to execute Windows `.exe` files on Linux.

### Option A: Debian Package (`.deb`) — Recommended

The `.deb` package installs the application under `/opt/WKU Circulation/`, creates `/usr/bin/wku-circulation`, configures `chrome-sandbox` (`4755 root:root`) and an AppArmor profile for Ubuntu 24.04/26.04+, installs multi-size `hicolor` PNG icons (`16x16` through `512x512`), and registers the desktop launcher.

1. Download **`WKU-Circulation-0.2.4-Ubuntu-26.04.deb`** and **`SHA256SUMS.txt`**.
2. Verify the checksum:
   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   ```
3. Install the package:
   ```bash
   sudo apt install ./WKU-Circulation-0.2.4-Ubuntu-26.04.deb
   ```
4. Launch **WKU Circulation** from the Ubuntu **Application Menu** (dock/task switcher shows the WKU Circulation icon) or from a terminal:
   ```bash
   wku-circulation
   ```

### Option B: Portable AppImage (`.AppImage`)

1. Download **`WKU-Circulation-0.2.4-Ubuntu-26.04-x86_64.AppImage`** and **`SHA256SUMS.txt`**.
2. Verify the checksum:
   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   ```
3. Mark the AppImage executable and run it:
   ```bash
   chmod +x WKU-Circulation-0.2.4-Ubuntu-26.04-x86_64.AppImage
   ./WKU-Circulation-0.2.4-Ubuntu-26.04-x86_64.AppImage
   ```

---

## 8. How to Use the Application

1. **Launch:** Open **WKU Circulation** from the Start Menu / Desktop shortcut (Windows) or Application Menu / `wku-circulation` command (Ubuntu).
2. **Sign In:** Enter your Koha staff username and password. Optionally enable **Remember Me** to securely persist your session across restarts.
3. **Dashboard (`/`):** Review branch-scoped circulation metrics, overdue counts, and quick navigation. Visibility can be toggled in Account preferences.
4. **Lookup (`/lookup`):** Search Koha **Patrons** (card number, borrower ID, or name), **Catalog** (title, author, ISBN), and **Items** (barcode, title, item number).
5. **Checkout (`/checkout`):** Scan or enter the patron card number and item barcode, confirm loan rules/due date, and complete checkout. Focus automatically returns to the scan input for rapid desk operation.
6. **Check-in (`/checkin`):** Scan or enter the returning item barcode to complete check-in and review item status.
7. **Active Loans (`/loans`):** Monitor active and overdue loans across authorized branches, renew eligible items, and export loan views.
8. **Reports (`/reports`):** Filter recorded audit activity by date range, search query, branch, activity type, status, or staff member (Superadmin only), inspect charts, and export **PDF** or **CSV** reports.
9. **Offline Forms (`/offline-forms`):** Generate offline circulation forms when network or Koha services are temporarily unreachable.
10. **Settings & Account (`/settings`, `/account`):** Superadmins manage app configuration, loan rules, and role assignments (`/users`); all users can switch language (`EN` / `አማርኛ`), theme, density, and zoom.

---

## 9. Login and User Roles

WKU Circulation validates staff credentials against Koha and enforces explicit application roles stored in PostgreSQL (`app_roles`):

| Role | Access Scope |
| :--- | :--- |
| **`stuloan` (Circulation Staff)** | Accesses circulation workflows (Checkout, Check-in, Lookup, Offline Forms), their own active loans, and their own activity reports. Cannot access User Management or global Settings. |
| **`superadmin` (Superadmin)** | Full access across all authorized WKU branches, including User Management (`/users`), Loan Rules & Settings (`/settings`), global Active Loans, and all staff activity in Reports (`/reports`). |

> **Security Note:** Koha administrative privileges alone do not grant `superadmin` access inside WKU Circulation unless explicitly assigned in `app_roles`.

---

## 10. Koha Integration

- **Authoritative Source:** Koha is the single source of truth for patron records, bibliographic records, items, active checkouts, and library branches (`GET /libraries`).
- **Expected WKU Branches:** `WKULIB1` (Main Library), `WKULIB` (Engineering and Agri Branch), `WKULIB2` (Wolkite Cluster), `WKULIB3` (Business and Social Science), `WKULIB4` (Community / Staff Apartment), `WKULIB5` (Community School Gubre), and `WKULIB6` (Butajira Branch).
- **Per-User Attribution:** Koha REST requests run via the Express backend using OAuth / staff session verification without sharing a single global staff identity across users.
- **Capability Checks:** On startup and lookup, responses are strictly validated with Zod schemas; missing or mismatched Koha capabilities surface explicit diagnostics rather than silent corruption.

---

## 11. Database and Backend Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Electron Main & Preload (Context-Isolated, Sandboxed)       │
│  • Custom frameless window & IPC bridge                     │
│  • OS-backed session vault (DPAPI / libsecret)              │
│  • Platform-aware GitHub Releases updater                   │
└───────────────────────────┬─────────────────────────────────┘
                            │ Local Loopback + Launch Token
┌───────────────────────────▼─────────────────────────────────┐
│ Local Express 5 Backend (@wku/server)                       │
│  • Serves React SPA (@wku/client)                           │
│  • Zod validation, Helmet, rate limiting, audit logging     │
│  • Mediates all Koha REST & PostgreSQL queries              │
└─────────────┬───────────────────────────────┬───────────────┘
              │                               │
┌─────────────▼─────────────┐   ┌─────────────▼───────────────┐
│ Koha REST API             │   │ PostgreSQL Database         │
│  • Patrons & Items        │   │  • app_roles & audit_log    │
│  • Active Loans & Renewals│   │  • circulation_transactions │
│  • Branch Metadata        │   │  • user_preferences          │
└───────────────────────────┘   └─────────────────────────────┘
```

- The React renderer has **no direct access** to PostgreSQL, Koha credentials, `.env` files, or Node.js APIs (`nodeIntegration: false`, `contextIsolation: true`, `sandbox: true`).
- Configuration is loaded only from trusted `.env` paths (never from bundled `resources/` or `.env.txt` files).

---

## 12. Application Updates

WKU Circulation includes a built-in **GitHub Releases Updater** (`electron/src/updater.ts`) that checks `digitalibrarywku/WKU-Circulation-Releases` on startup and periodically:

- **Windows (`win32`):** Downloads only the official NSIS `.exe` installer, verifies the `MZ` executable header and `SHA256SUMS.txt` digest, launches the installer, and exits gracefully.
- **Ubuntu `.deb` (`linux`):** Downloads only the `.deb` package, verifies the `ar` archive header (`!<arch>\n`) and SHA-256 digest, installs via **PolicyKit (`pkexec apt-get install`)** with native Ubuntu authentication, and relaunches the app.
- **Linux `.AppImage` (`linux` with `APPIMAGE`):** Downloads only the `.AppImage`, verifies the ELF header (`\x7fELF`) and SHA-256 digest, replaces the running AppImage atomically with `0755` permissions, and relaunches.
- **Cross-Platform Safety:** Incompatible installers (such as `.exe` files on Linux) are automatically rejected and purged from the local updates cache.

---

## 13. Uninstallation

### Windows
- Open **Settings → Apps → Installed apps → WKU Circulation → Uninstall** (or run the uninstaller from the installation directory).
- By default, existing PostgreSQL databases, Koha records, and local preferences are preserved unless you explicitly opt in to removing local application data during uninstall.

### Ubuntu Linux
- **`.deb` installation:**
  ```bash
  sudo apt remove wku-circulation
  ```
- **`.AppImage`:** Delete the `.AppImage` file (and optionally remove cached desktop settings in `~/.config/WKU Circulation/`).

---

## 14. Troubleshooting

| Issue | Resolution |
| :--- | :--- |
| **Ubuntu fails to launch or sandbox error** | Ensure you installed via `sudo apt install ./WKU-Circulation-0.2.4-Ubuntu-26.04.deb` (so `postinst` configures `chrome-sandbox` and AppArmor). For `.AppImage`, ensure `chmod +x` is set; the app automatically enables `--no-sandbox` for FUSE AppImage runs. |
| **Run Ubuntu startup diagnostics** | Run `wku-circulation --diagnose` in a terminal to print a safe JSON summary (version, distro, packaged resources, and `.env` path resolution) and inspect `~/.config/WKU Circulation/logs/startup.log`. |
| **Update error on Linux (`pkexec` canceled or missing)** | If PolicyKit authentication is canceled or `pkexec` is unavailable, install the verified package manually using the path shown in the banner: `sudo apt install "/path/to/WKU-Circulation-0.2.4-Ubuntu-26.04.deb"`. |
| **PostgreSQL unavailable on launch** | The app opens the setup/connection diagnostics screen instead of crashing. Verify PostgreSQL is running and your trusted `.env` configuration is valid, then click **Retry**. |
| **Koha unreachable / network offline** | Verify Koha base URL and OAuth settings in `.env` and network access to the Koha server. Use **Offline Forms** (`/offline-forms`) when Koha is offline. |
| **Session stays in memory / login issues** | On Windows, ensure DPAPI user profile access is intact; on Linux, ensure `libsecret-1-0` and a desktop keyring service are running. |

---

## 15. Security and Data Protection

- **Zero Bundled Secrets:** `.env`, `koha.env`, and native session vault files are excluded from Electron `asar` and `extraResources` packaging.
- **OS-Backed Credential & Session Storage:** Remembered sessions and secrets are encrypted with purpose-bound **Windows DPAPI** or **Linux `libsecret`** and restricted file ACLs.
- **Strict IPC & Navigation Isolation:** All Electron IPC handlers verify the owning `BrowserWindow` and main-frame origin (`isNativeSender`), deny arbitrary `window.open`, and block untrusted redirects.
- **Verified Updates:** Downloads are restricted to official HTTPS GitHub Release hosts, checked by magic bytes, and verified against `SHA-256` checksums before execution.

---

## 16. Development and Build Instructions

### Prerequisites
- Node.js `>= 22.18.0` and npm `>= 10.0.0`
- Local PostgreSQL test database (names ending in `_test` for development/test runs)

### Common Commands

```bash
# Install dependencies
npm ci

# Start development server (shared, server, client, electron)
npm run dev

# Run verification checks
npm run lint
npm run typecheck
npm run test
npm run check:contrast

# Full production build (all workspaces)
npm run build
```

### Packaging Installers

- **Windows (`.exe` NSIS + portable):**
  ```bash
  npm run package:win
  ```
- **Ubuntu Linux (`.deb` + `.AppImage`):**
  ```bash
  npm run build
  npm run package:linux -w @wku/electron
  ```
- **Dry-run GitHub Release check & SHA-256 generation:**
  ```bash
  node scripts/publish-github-release.mjs --dry-run
  ```

---

## 17. Project Structure

```text
WKU Circulation System/
├── client/          # React 19 + Vite + Tailwind CSS frontend (@wku/client)
├── server/          # Express 5 API, Koha REST client, PostgreSQL layer (@wku/server)
├── shared/          # Shared TypeScript types, Zod schemas, update contracts (@wku/shared)
├── electron/        # Electron main process, preload, NSIS & Linux build assets (@wku/electron)
├── public/          # Official WKU Circulation logo assets (logo.ico, logo.png)
├── scripts/         # Build, env check, contrast check, DB diagnostics, and release scripts
├── tests/           # Vitest unit/API suites, Playwright E2E, and native smoke tests
├── docs/            # Architecture, branches, endpoints, security, and setup docs
└── package.json     # Root workspace scripts and dependency configuration
```

---

## 18. License and Credits

- **Maintainer:** Wolkite University Library (`digitalibrary@wku.edu.et`)
- **Releases Repository:** [`digitalibrarywku/WKU-Circulation-Releases`](https://github.com/digitalibrarywku/WKU-Circulation-Releases)
- **License:** Private internal university circulation system (see `package.json` `"private": true`).
