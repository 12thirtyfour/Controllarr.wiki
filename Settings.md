# Settings Reference

This page documents Controllarr's core configuration sections under **Settings** in the web UI.

> [!TIP]
> Click **Setup Wizard** in the **Settings → General** toolbar anytime to re-run the guided 6-step setup flow (Security & Access, Base Library Path, Internet Archive Keys, Preferred Archives, and Optional Metadata Scrapers).

---

## Host

Configure how Controllarr binds to your network and handles reverse proxies:

* **Bind Address**: Use `*` to listen on all interfaces or `127.0.0.1` to restrict access to localhost (recommended when behind a reverse proxy).
* **Port Number**: Default is **`7050`**. Changing the port requires restarting Controllarr.
* **URL Base**: Set a path prefix (e.g. `/controllarr`) if hosting behind a subfolder reverse proxy.
* **Allowed Hosts**: Comma-separated list of allowed `Host` header values when accessing Controllarr through a reverse proxy or custom domain. Use `*` only on trusted local networks.

---

## Security

Configure authentication, HTTPS, and network trust policies:

* **Authentication Method**: Choose between **Forms (Login Page)**, **Basic (Browser Popup)**, or **External (OIDC / Reverse Proxy)**. Authentication is required when Controllarr is exposed outside private local networks.
* **Authentication Required**: Controls whether local LAN addresses (`Disabled for Local Addresses`) bypass login or whether authentication is enforced for all requests (`Enabled`).
* **API Key**: Used by external scripts, downloaders, and `/api/v5` or `/api/v3` requests via the `X-Api-Key` header.
* **Certificate Validation**: Controls TLS validation for outbound indexer and download client connections (`Enabled`, `Disabled for Local Addresses`, or `Disabled`).
* **Trusted Networks**: Comma-separated CIDR ranges (e.g. `192.168.1.0/24`) allowed to pass `X-Forwarded-For` headers when behind a reverse proxy.

---

## Updates

Controllarr includes a built-in updater backed by official GitHub Releases:

* **Branch**:
  * `main`: Stable production releases (`v1.0.0+`).
  * `develop`: Pre-release/staging branch for testing fixes from source.
* **Automatic**: Automatically downloads and applies updates when a new release is published (disabled inside Docker containers, where image updates should be pulled instead).
* **Mechanism**: Built-in updater, Docker, or external package script.

---

## Remote Path Mappings

If your download client runs in a different container, VM, or machine than Controllarr and reports a different filesystem path for completed downloads:

* **Host**: Must match the exact host string configured in your Download Client settings.
* **Remote Path**: The path prefix reported by the download client (e.g. `/data/downloads/`).
* **Local Path**: The corresponding path as seen by Controllarr (e.g. `/downloads/`).

---

## Collection Settings & Community Patch Sources

Under **Settings → Collection Settings**, configure:

* **Default Collection Strategy**: Choose between **1G1R** (Per Game or Per Region) and **Completionist**, along with default revision preference (`Newest`, `Original Retail`, or `Pinned`).
* **Unofficial Content Defaults**: Toggle default tracking for Unlicensed games, ROM Hacks, Fan Translations, and Aftermarket & Homebrew.
* **Automatically Download Required BIOS Files**: Optionally auto-fetch required BIOS/firmware files when adding a platform.
* **GitHub Personal Access Token (Optional)**: Optional token (no scopes required for public repos) to raise GitHub API rate limits when searching for ROM hacks and homebrew.

---

## Metadata and Verification

Under **Settings → Metadata & Verification**, configure:

* **Metadata Scrapers**: IGDB, ScreenScraper, TheGamesDB, and Libretro/LaunchBox with priority ordering, live rate-limit/quota counters, and a **Test Connection** button.
* **DAT Verification Catalogs**: Automated daily sync (`No-Intro`, `Redump`, `TOSEC`, `Libretro DAT`, `MAME Software Lists`, `HTGDB / SMDB`, `GameTDB`) with supplemental zero-duplicate title ingestion and an interactive **Platform × Database × Checksum Matrix** with a searchable `DatEntries` checksum inspector.
* **ROM Hack & Translation Sources**: Automated patch-first lookup queries Romhack Plaza, Internet Archive (including **ROMHacking.net Archive** mirrors), and GitHub Releases.
* **Gamelist Export**: Automatic `gamelist.xml` generation for EmulationStation / ES-DE / Batocera.

---

## Indexers & Prowlarr Sync

Under **Settings → Indexers**, click **Prowlarr Sync** in the toolbar to connect Controllarr directly to your Prowlarr instance, preview Usenet and Torrent indexers, and sync them automatically with console categories (`1000`–`1180`) and non-game category filtering enabled. Manual **Prowlarr (Usenet)** and **Prowlarr (Torrent)** presets are also available when clicking **+**.
