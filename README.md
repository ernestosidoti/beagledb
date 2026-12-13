<p align="center">
  <img src="./docs/assets/beagledb-icon.png" alt="BeagleDB" width="96" />
</p>

<h1 align="center">BeagleDB 🐶</h1>

<p align="center">
  <strong>Fast, Free Multi-Engine Database Client for macOS, Windows &amp; Linux</strong><br/>
  MySQL • MariaDB • PostgreSQL • SQLite • SQL Server • MongoDB • Redis
</p>

<p align="center">
  <a href="https://ernestosidoti.github.io/beagledb/"><strong>🌐 Official Website (EN)</strong></a> •
  <a href="https://ernestosidoti.github.io/beagledb/it/"><strong>🇮🇹 Sito Italiano</strong></a> •
  <a href="https://github.com/ernestosidoti/beagledb/releases/latest"><strong>⬇ Download v1.0.1</strong></a> •
  <a href="https://snapcraft.io/beagledb"><strong>🐧 Ubuntu Snap Store</strong></a> •
  <a href="https://ernestosidoti.github.io/beagledb/BeagleDB-Manual.html"><strong>📖 Manual</strong></a> •
  <a href="https://ernestosidoti.github.io/beagledb/llms.txt"><strong>🤖 llms.txt</strong></a> •
  <a href="https://github.com/ernestosidoti/beagledb/discussions"><strong>💬 Forum</strong></a>
</p>

---

![BeagleDB Workbench](./docs/assets/en/01-workbench.png)

## 🇬🇧 Key Features

- **100% Free & Unlimited** — zero subscriptions, zero paywalls, zero limits on connections or rows.
- **7 Native Database Engines**: MySQL, MariaDB, PostgreSQL, SQLite, SQL Server (MSSQL), MongoDB, and Redis.
- **Export & Import Wizard (10 Formats)**: Excel (`.xlsx` / `.xls`), Apache Parquet (`.parquet`), DBase (`.dbf`), CSV, TXT, JSON, XML, HTML, and SQL — including automatic `New Table` creation and 6 import modes.
- **60fps Virtualized Data Grid**: Keyset pagination for multi-million-row tables, visual Filter Builder, multi-column sorting, and inline editing.
- **SSH2 Tunnels & macOS Keychain**: Passwords and passphrases encrypted natively in macOS Keychain, with automatic SSH reconnect after macOS sleep.
- **Built-in Web / Tailscale Mode**: Enable the embedded Web server in Settings to control BeagleDB from any PC, Mac, or iPad browser on your private Tailscale network using your Mac's SSH keys.
- **Fast Migration from Navicat**: Import `.ncx` connections, AES-256-GCM encrypted connection bundles, and `.sql` query folders.
- **Automatic Update Notifier**: Built-in notification and direct `.dmg` download whenever a new version is released.

### ⬇ Download & Installation (macOS, Windows & Linux)

- **macOS Apple Silicon (M1–M4, Apple Notarized ✅):** [`BeagleDB-1.0.1-arm64.dmg`](https://github.com/ernestosidoti/beagledb/releases/download/v1.0.1/BeagleDB-1.0.1-arm64.dmg)
- **macOS Intel (x64, Apple Notarized ✅):** [`BeagleDB-1.0.1-x64.dmg`](https://github.com/ernestosidoti/beagledb/releases/download/v1.0.1/BeagleDB-1.0.1-x64.dmg)
- **Windows 10 / 11 (x64 Setup):** [`BeagleDB-1.0.1-Setup-x64.exe`](https://github.com/ernestosidoti/beagledb/releases/download/v1.0.1/BeagleDB-1.0.1-Setup-x64.exe)
- **Linux Ubuntu Snap Store:** [`snapcraft.io/beagledb`](https://snapcraft.io/beagledb) → `sudo snap install beagledb`
- **Linux Ubuntu / Debian / Mint (`.deb`):** [`BeagleDB-1.0.1-amd64.deb`](https://github.com/ernestosidoti/beagledb/releases/download/v1.0.1/BeagleDB-1.0.1-amd64.deb) → `sudo apt install ./BeagleDB-1.0.1-amd64.deb`
- **Linux Universal (`.AppImage`):** [`BeagleDB-1.0.1-x86_64.AppImage`](https://github.com/ernestosidoti/beagledb/releases/download/v1.0.1/BeagleDB-1.0.1-x86_64.AppImage) → `chmod +x BeagleDB-1.0.1-x86_64.AppImage && ./BeagleDB-1.0.1-x86_64.AppImage`

macOS builds are **officially signed and notarized by Apple** (zero Gatekeeper warnings). On Windows, if SmartScreen prompts on first launch: click **More info → Run anyway**.

### ⚡ Quick Comparison (Free Alternative to Navicat, TablePlus, DBeaver & DataGrip)

| Feature | BeagleDB | Navicat Premium | TablePlus | DBeaver CE | DataGrip |
|---|---|---|---|---|---|
| **Pricing** | **100% Free (Unlimited)** | Paid (~$69.99/mo or ~$1,399) | Free capped (2 tabs); Pro ~$99+ | Free CE (Pro ~$110–$250/yr) | Paid (~$99–$229/yr) |
| **SQL + NoSQL (7 Engines)** | **All 7 included free** | Paid | Limited in free tier | MongoDB/Redis require Pro | Paid |
| **Excel (.xlsx) & Parquet** | **Built-in free** | Paid | CSV/SQL focus | Requires Pro | Limited |
| **Navicat `.ncx` Import** | **Built-in** | Native | No | No | No |
| **Built-in Web / Tailscale Mode** | **Built-in (1-click)** | Separate cloud | No | Separate CloudBeaver | No |
| **Runtime** | **Fast Desktop (No JVM)** | Native Desktop | Native Desktop | Heavy JVM | Heavy JVM |

### 💬 Community, Updates & Support

- **Forum & Feedback**: Join [**GitHub Discussions**](https://github.com/ernestosidoti/beagledb/discussions) for Q&A, bug reports, and feature ideas.
- **Get Email Updates**: Click **Watch → Custom → Releases & Discussions** at the top right.
- **Support Development**: If BeagleDB saves you time every day, consider buying me a coffee on [**PayPal**](https://paypal.me/sidoti/10).

---

## 🇮🇹 Italiano

**BeagleDB** è un client database desktop **veloce, familiare e 100% gratuito** per **macOS (Apple Silicon & Intel)**, **Windows (x64)** e **Linux (`.deb` / `.AppImage`)**, senza abbonamenti né limitazioni.

- **7 motori nativi**: MySQL, MariaDB, PostgreSQL, SQLite, SQL Server, MongoDB e Redis.
- **Export & Import Wizard (10 formati)**: Excel (`.xlsx`/`.xls`), Apache Parquet, DBase (`.dbf`), CSV, TXT, JSON, XML, HTML e SQL con creazione automatica di nuove tabelle.
- **Griglia virtualizzata a 60fps** per tabelle da milioni di righe, **Tunnel SSH2 + Portachiavi**, **Modalità Web / Tailscale**, **migrazione rapida da Navicat** e **notifiche automatiche di aggiornamento**.
- **Installazione**: scarica il pacchetto per il tuo sistema da [Releases](https://github.com/ernestosidoti/beagledb/releases/latest) (`.dmg` su macOS, `Setup .exe` su Windows, `.deb` o `.AppImage` su Linux).
- **Community & Supporto**: [Forum GitHub Discussions](https://github.com/ernestosidoti/beagledb/discussions) • [Manuale Online](https://ernestosidoti.github.io/beagledb/BeagleDB-Manual.html) • [Supporta su PayPal](https://paypal.me/sidoti/10).
