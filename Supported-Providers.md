# Supported Providers

Controllarr supports indexers, download clients, metadata scrapers, and notification connections tailored for console ROMs and disc images.

---

## Indexers

### Newznab (Usenet)
Standard Newznab API indexers configured for console categories (`1000` Console and `8000` Other) without TV season/episode query bleed.

### Torznab (BitTorrent)
Torznab / Prowlarr indexers supporting console game searches, multi-file collection packs, and ROM release parsing.

### Internet Archive (`InternetArchive`)
Built-in direct HTTPS indexer for public preservation collections (No-Intro, Redump, TOSEC, HTGDB/SMDB, and single-item archives).

### Direct Community Sources (Built-In)
**Lexaloffle BBS** (PICO-8) and **Uzebox.org** (Uzebox) are queried automatically after your configured indexers when searching those platforms—no manual indexer setup required.

---

## Download Clients

### Usenet
* **SABnzbd**
* **NZBGet**

### BitTorrent
* **qBittorrent**
* **Transmission**
* **Deluge**
* **rTorrent / ruTorrent**
* **uTorrent**
* **Vuze / BiglyBT**
* **Flood**
* **Aria2**
* **Hadouken**
* **Download Station**

### Direct HTTPS
* **Internet Archive HTTP Downloader** (built-in multi-connection / resumable downloader with automatic archive extraction and hash verification).

---

## Metadata Scrapers

Configure priority order, API credentials, and live quota monitoring under **Settings → Metadata & Verification**:

* **IGDB** (Twitch OAuth Client ID & Secret)
* **ScreenScraper** (Developer + User credentials with live daily quota tracking)
* **TheGamesDB** (API key with live monthly allowance tracking)
* **Libretro / LaunchBox** (fallback artwork and metadata)

---

## Notifications & Connections

Controllarr supports notifications for **Game Grabbed**, **ROM Imported**, **Health Issues**, and **Updates** via:

* Discord, Slack, Telegram, Pushover, Gotify, Ntfy, Webhook, Email, and Custom Scripts.
