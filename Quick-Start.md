# Quick Start Tutorial

> [!WARNING]
> **Release Candidate (`v1.0.0-rc.4.5`) — Do Not Use on an Established Library**  
> Controllarr is currently in **Release Candidate (`v1.0.0-rc.4.5`)**. Do **not** trust pre-release builds with an already established ROM or game library. Always test using a **separate copy** of your library to prevent any potential file loss until a final stable build (`v1.0.0+`) is released and verified across a broader user base.

This guide takes you through setting up Controllarr, adding your first game console, scanning your existing collection, and downloading or playing a title.

---

## Step 1: First-Run Setup Wizard

1. Start Controllarr.
2. In your web browser, open:
   ```text
   http://localhost:7050
   ```
3. On first start (when authentication is not yet configured), Controllarr automatically launches the **6-Step Setup Wizard**:
   1. **Security & Access**: Configure your login method (`Forms`, `Basic`, `External`, or `OIDC`), username/password, and allowed hosts.
   2. **Base Library Path**: Choose the root folder where your console ROMs live (e.g., `/roms` or `D:\Games\ROMs`).
   3. **Internet Archive Keys** *(Optional)*: Link your free Internet Archive S3 keys from `https://archive.org/account/s3.php` for higher reliability and access to login-gated items (anonymous mode works out of the box).
   4. **Preferred Archives** *(Optional)*: Add curated Internet Archive collection/item URLs in priority order, or skip to search Internet Archive broadly.
   5. **Metadata Scrapers** *(Optional)*: Add optional credentials for **ScreenScraper**, **IGDB**, or **TheGamesDB** (built-in No-Intro/Libretro and LaunchBox metadata work automatically).
   6. **Summary**: Review your configuration and click **Finish & Add Your First Platform**.

> [!TIP]
> You can re-launch the Setup Wizard anytime from **Settings** → **General** → **Setup Wizard**.

---

## Step 2: Configure Additional Root Folders (Optional)

Controllarr organizes game files into structured directory hierarchies according to console manufacturers:

1. Go to **Settings** → **Media Management**.
2. Under **Root Folders**, click **Add Root Folder**.
3. Select or enter the path where you store your console ROMs (e.g., `/Volumes/Games/ROMs` or `D:\Games\ROMs`).
4. Controllarr will automatically create hardware-standard platform subdirectories (such as `Nintendo/Super Nintendo Entertainment System/USA/`).

---

## Step 3: Add Your First Game Platform

1. In the sidebar, click **Library** (`/platforms`).
2. Click **+ Add Platform**.
3. Select the console you want to manage (e.g., *Super Nintendo Entertainment System*, *PlayStation*, or *Game Boy Advance*).
4. Choose your **Collection Profile**:
   * **1 Game 1 ROM (1G1R)**: Retains only the best regional release and newest revision, eliminating clone clutter.
   * **Completionist / Preservationist**: Tracks and stores every regional release, revision, and alternate edition.
5. Choose your **Monitor** option (`All ROMs`, `Default Region`, `All Retail`, `Non-Retail`, or `None`) and optionally check **Start search for missing ROMs** (which searches for platform collection packages first).
6. Click **Add Platform** — Controllarr will automatically create the platform's root directory and regional folder structure on disk.

---

## Step 4: Scan and Ingest Existing ROMs

If you already have game files or disc images on your hard drive:

1. Open your console view in Controllarr.
2. Click **Scan & Ingest**.
3. Point Controllarr to your unorganized folder or archive directory.
4. Controllarr will:
   * Calculate CRC32, MD5, and SHA-1 checksums without unpacking zip/7z archives when possible.
   * Cross-reference hashes against official **No-Intro** or **Redump** catalogs.
   * Move or copy the files into your canonical root folder layout.
   * Fetch cover artwork, developer info, release dates, and descriptions from **IGDB**.

---

## Step 5: Connect an Acquisition Source

Controllarr can automatically acquire missing titles from three distinct sources:

1. Navigate to **Settings** → **Indexers**.
2. Click **Prowlarr Sync** in the toolbar to import your Usenet (`Newznab`) and Torrent (`Torznab`) indexers from Prowlarr with console game categories (`1000`–`1180`) enabled automatically, **or** click **+** to add an indexer manually:
   * **Internet Archive**: Enter your public archive endpoints or S3 keys for instant direct HTTP downloads. Pre-configured with automatic connection testing and secure download extension filters.
   * **Usenet (Newznab)**: Select a preset (e.g. Prowlarr (Usenet), NZBgeek, DrunkenSlug, DOGnzb) to auto-populate the provider name. Controllarr routes searches via general queries (`t=search`) directly targeting **`1000` (Console)** and **`8000` (Other)** categories without TV season or episode filtering.
   * **Torznab**: Add your torrent indexer or **Prowlarr (Torrent)** preset with minimum seed criteria.
3. Configure your download client in **Settings** → **Download Clients** (Internet Archive HTTP client, SABnzbd, NZBGet, qBittorrent, Transmission, etc.). Download categories default to **`ROMs`**.

---

## Step 6: Search & Add Games

1. Click the **Search** icon in the top navigation bar.
2. Type the name of a title (e.g., *Chrono Trigger* or *Metal Gear Solid*).
3. Controllarr displays matching titles across all platforms.
4. Click **+ Add & Search**: Controllarr will auto-provision the platform if not already monitored, dispatch searches across your indexers according to your protocol priority, and notify you when the game is verified and ready.
5. **Platform-Wide Collections vs. Single ROMs**: On any platform details page, **Search Monitored** searches for individual monitored ROMs, while **Collection Search** queries indexers for full platform packs, complete sets (`@NES2.0`, `[Nintendo - Nintendo 64`, etc.), and 1G1R archives. Multi-game `.zip` collection archives are automatically extracted and verified per-ROM on import.

---

## Step 7: Play or Export!

* **In-Browser Play**: Click the **Play** button on any supported 8-bit, 16-bit, or handheld **ROM entry** to boot it directly in your browser.
* **Activity & Utilities**: Monitor live transfer **Speed**, **Progress**, **Time Left**, and live importing stages (`Extracting`, `Verifying`, `Compressing`, `Moving`, `Copying`) in **Activity → Queue**, review imported releases with their **Source** in **Activity → History**, and access **BIOS Files**, **ROM Patcher**, **Virtual Libraries**, and **SD Card Exporter** under **Activity → Utilities**.
* **Desktop Launcher**: Click **Launch in Emulator** to trigger a native emulator session on your PC or Mac via `controllarr://play/{gameId}`.
* **SD Card Exporter**: Click **Export to SD** to transfer your curated collection formatted specifically for your flash cart, MiSTer, or handheld!
