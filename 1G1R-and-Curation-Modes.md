# 1G1R & Curation Modes

Controllarr empowers you to define the exact type of video game collection you want to maintain—whether a streamlined **1 Game 1 ROM (1G1R)** library or a comprehensive **Completionist** archive. This document details the **UI routes**, **`Settings → Collection Settings`**, the **Add / Import Platform** curation controls, and the **Platform Details** library views.

---

## Navigation & UI Routes

Controllarr's primary library interface uses `/platforms` endpoints:

* **Platform Index (`/platforms`)**: The main library landing page displaying all monitored gaming systems with authentic hardware photography, platform statistics, and quick system actions.
* **Platform Details (`/platforms/:titleSlug`)**: The detailed view for a specific console, add-on, or handheld (e.g., `/platforms/nes`, `/platforms/fds`, or `/platforms/genesis`). Displays an oversized 70%-opacity hardware backdrop in the header and organizes the complete title catalog into your custom-ordered regional sections (starting with all regions collapsed by default so 1,000+ game catalogs load cleanly).
* **Collection Settings (`/settings/collection`)**: Dedicated settings page for global collection defaults (1G1R vs. Completionist, 1G1R Scope, Preferred Revision, Unofficial Content defaults, and Drag-and-Drop Region Ordering).

---

## Global Defaults (`Settings → Collection Settings`) vs. Per-Platform Curation

You can configure your global collection defaults in **Settings → Collection Settings** (`/settings/collection`), and override or customize those settings when adding (`/add/new`) or importing (`/add/import`) any individual platform:

### 1. Collection Strategy (`Collection Type`)
Controls how Controllarr curates and displays regional releases and revisions across the platform catalog:

* **`1G1R (1 Game 1 ROM)`**: Evaluates all released retail dumps for a title against your region hierarchy and monitors only **one** preferred released version per game or per region based on the **`1G1R Scope`** dropdown (`Per Game` or `Per Region`).
* **`Completionist (All Revisions, Regions & Variants)`**: Tracks and monitors all documented revisions, regional releases, prototypes, betas, demos, and variants in the catalog.

> [!IMPORTANT]
> **Demos, Prototypes & Betas Are Never Considered for 1G1R**  
> Pre-release builds—including **Demos, Prototypes (`Proto`), Betas, Samples, Promos, Previews, and Kiosk builds**—are strictly excluded from 1G1R selection and automatic monitoring. 1G1R always selects a released retail version. Pre-release dumps are tracked and expandable in **Completionist** mode.

---

### 2. Preferred Revision (1G1R)
Determines which retail ROM revision Controllarr prioritizes when multiple released revisions exist in 1G1R mode:

* **`Newest / Latest Revision (Rev A, v1.1, v1.2)`**: Prioritizes late-stage bug-fix revisions and updated retail ROM dumps.
* **`Original Retail Release (Rev 0 / v1.0)`**: Prioritizes the initial retail launch dump (`Rev 0` / `v1.0`).
* **`Pinned Version / Tag`**: Prioritizes a specific revision tag (e.g., `Rev A`, `Rev 1`, `v1.1`).

*(Note: Even if your global default strategy in **Settings → Collection Settings** is set to **Completionist**, you can still configure your default 1G1R Scope and Revision preferences so any platform overridden to 1G1R inherits your preferred defaults).*

---

### 3. Automatic Platform-Aware Compression (`Compression`)
Instead of requiring manual container format selection per console, Controllarr provides an **`Enable Compression`** option when adding or importing a platform:

* **Disabled (Uncompressed)**: Leaves imported ROMs and disc images in their native uncompressed format (`.nes`, `.sfc`, `.gba`, `.iso`, `.bin/.cue`).
* **Enabled (Auto Format)**: Automatically compresses files using the canonical lossless format appropriate for that platform:
  * **Optical Disc Systems (PS1, PS2, Sega CD, Saturn, Dreamcast, TurboGrafx-CD, 3DO, CD-i, Neo Geo CD, Jaguar CD)**: Converts to **`.chd`** via `chdman`.
  * **GameCube & Wii**: Converts to **`.rvz`** via `dolphin-tool`.
  * **Cartridge & Handheld Systems**: Repacks into canonical **`.zip`** archives.

---

## Platform Details Library Views: 1G1R vs. Completionist

When opening any platform page (`/platforms/:titleSlug`), **all regional sections start collapsed by default** so large catalogs with 1,000+ entries remain fast and easy to navigate. Expanding a region renders the table according to the platform's configured collection strategy:

* **In `1G1R` Mode**: Displays **only the single winning retail ROM row** per game (no `+N versions` button), giving you a clean 1-Game-1-ROM list.
* **In `Completionist` Mode**: Groups all revisions, regional variants, betas, and prototypes of each game under a single primary row with an expandable **`+N versions`** button (`+X versions` / `Hide versions`) so you can expand and inspect or monitor every documented dump of that title on demand.

---

## Platform Monitoring Options & Trickle-Up Behavior

When adding or editing a platform, you can choose how Controllarr monitors ROMs:
* **`All ROMs`**: Monitors all retail and non-retail entries in the catalog.
* **`Default Region`**: Monitors only titles in your configured primary/default region.
* **`All Retail`**: Monitors all retail releases across regions (excluding prototypes, betas, demos, homebrew, and hacks).
* **`Non-Retail`**: Monitors non-retail releases (homebrew, translations, hacks, prototypes, betas).
* **`None`**: Adds the platform without monitoring any ROMs automatically.

Toggling monitoring on an individual ROM trickles up to mark its parent region and platform as monitored without cascading down to unmonitored sibling ROMs.
