# Welcome to the Controllarr Wiki

> [!WARNING]
> **Release Candidate (`v1.0.0-rc.4.5`) — Do Not Use on an Established Library**  
> Controllarr is currently in **Release Candidate (`v1.0.0-rc.4.5`)**. Do **not** trust pre-release builds with an already established ROM or game library. Always test using a **separate copy** of your library to prevent any potential file loss until a final stable build (`v1.0.0+`) is released and verified across a broader user base.

Welcome to the official documentation and user guide for **Controllarr**, the automated console ROM and game library manager for retro and modern systems.

Controllarr brings the familiar, automated architecture of media managers into the console gaming ecosystem. Whether you are defining a streamlined **1 Game 1 ROM (1G1R)** library or maintaining a full **Completionist** preservation archive across all revisions and regions, organizing multi-disc optical images, verifying system BIOS files, or preparing an SD card or Virtual Symlink Library for your favorite flash cart, FPGA, or handheld device, this wiki covers everything you need to know.

---

## 📚 Quick Navigation

### Getting Started
* **[Installation Guide](Installation-Guide)** — Setting up Controllarr on macOS, Linux, and Windows, configuring ports, reverse proxies, and database storage (SQLite / PostgreSQL).
* **[Quick Start Tutorial](Quick-Start)** — Step-by-step walkthrough from adding your first console platform (`/platforms`) to playing your first game.

### Library Organization & Curation
* **[1G1R & Curation Modes](1G1R-and-Curation-Modes)** — Detailed guide to **Settings → Collection Settings**, the `/platforms` UI routes, Add/Import Platform curation options, **1G1R** vs. **Completionist** library views, and revision preferences.
* **[Supported Platforms & Regional Model](Supported-Platforms)** — Comprehensive list of supported home consoles, add-ons, handhelds, short codes, and the HTGDB 10-Region Model (`US`, `EUR`, `JPN`, `Other Regions`, `Unlicensed`, `Aftermarket & Homebrew`, `Translations`, `ROM Hacks`, `Utilities`, `Books, Magazines, and Samplers`).
* **[Core Concepts & Curation](Core-Concepts)** — Understanding flexible collection curation (1G1R & Completionist), drag-and-drop region ordering, revision preferences, and the unified `{Platform}/{Region}/{Game Title}` naming format.
* **[Ingestion & Hash Verification](Ingestion-and-Hash-Verification)** — How Controllarr scans, verifies, and unpacks ROMs using No-Intro, Redump, and TOSEC DAT checksums (CRC32, MD5, SHA-1).
* **[BIOS Files](Platform-BIOS-Matrix)** — Inspecting, hashing, and auto-downloading required system BIOSes and firmwares under **Library → BIOS Files** with strict per-console and per-add-on isolation.

### Hardware Sync & Emulation
* **[Virtual Libraries](Virtual-Libraries)** — Creating live, non-destructive symlinked/junctioned folder structures formatted for MiSTer FPGA, RetroArch, Analogue Pocket, OnionOS, Batocera, and ES-DE.
* **[Hardware Target Exporter](Hardware-Target-Exporter)** — Exporting curated libraries to SD cards for MiSTer FPGA, Analogue Pocket, OnionOS, GarlicOS, EverDrive, and Optical Drive Emulators (ODEs).
* **[In-Browser Play & Desktop Emulation](In-Browser-Play-and-Emulators)** — Using the Libretro web player, one-click desktop app hand-off (`controllarr://play/`), and live RetroAchievements integration.

### Acquisition & Automation
* **[Acquisition & Indexers](Acquisition-and-Indexers)** — Setting up the 3-way acquisition engine: Internet Archive (HTTP/S3), Usenet (Newznab 1000/8000), and BitTorrent (Torznab).
* **[Download Clients](Download-Clients)** — Configuring Usenet (SABnzbd, NZBGet), Torrent (qBittorrent, Transmission, Deluge), and built-in HTTPS download clients.
* **[Supported Providers](Supported-Providers)** — Complete list of supported indexers, download clients, metadata scrapers, and notification connections.

### Developers & Advanced Users
* **[Settings Reference](Settings)** — Host, Security, Updates, Remote Path Mappings, Custom Formats, and Metadata & Verification configuration.
* **[System Health Checks](System-Health-Checks)** — Explanations and resolutions for every warning and error under **System → Status**.
* **[REST API Reference](API-Reference)** — OpenAPI documentation for `/api/v3` and `/api/v5` endpoints, authentication, and webhooks.
* **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Resolving common errors, log analysis, database tuning, and performance optimizations.

---

## 🎯 Controllarr Philosophy

1. **Flexible Collection Curation**: Define the exact type of library you want to maintain—from a clean **1G1R** set (per-game or per-region) to a comprehensive **Completionist** collection tracking every documented revision, regional variant, prototype, beta, and aftermarket release.
2. **Retail & Canonical First**: Every ROM and disc image is cross-referenced against official No-Intro, Redump, and TOSEC catalogs before categorization.
3. **Hardware & Add-On Accuracy**: Directory layouts, strict per-console/add-on BIOS isolation, and FAT32-safe alphabetical splitting follow the proven **Hardware Target Game Database (HTGDB / SMDB)** specifications used across FPGA and flash-cart communities.
4. **Seamless Acquisition**: Three distinct download protocols (Direct HTTPS archives, Usenet, and BitTorrent) prioritized according to your personal ranking with real-time queue speed and history logging.
5. **Authentic Console Experience**: Regional hardware photography, 16 console UI themes (`NES`, `Famicom`, `Sega Master System`, `SNES`, `Super Famicom`, `Sega Genesis`, `Sega Mega Drive`, `Game Boy DMG-01`, `TurboGrafx-16`, `Atari Jaguar`, `Sony PlayStation`, `Sony PlayStation 2`, `GameCube`, `Microsoft Xbox`, `Microsoft Xbox 360`, `Nintendo Wii`), live RetroAchievements progress, and one-click play functionality.
