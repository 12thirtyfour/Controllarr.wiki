# 1G1R & Curation Modes

Controllarr provides flexible curation strategies and revision management tools tailored specifically for video game collections. This document details the **UI routes**, the **Add / Edit Platform** curation controls, **Global Media Management Defaults**, and the **Platform Details** version grouping capabilities.

---

## Navigation & UI Routes

Controllarr's primary library interface uses `/platforms` endpoints:

* **Platform Index (`/platforms`)**: The main library landing page displaying all monitored gaming systems with authentic hardware photography, platform statistics, and quick system actions.
* **Platform Details (`/platforms/:titleSlug`)**: The detailed view for a specific console platform (e.g., `/platforms/nintendo-snes` or `/platforms/sega-genesis`). Displays the complete title catalog organized into your custom-ordered regional sections, disc usage, and grouped version controls.

---

## Global Defaults vs. Per-Platform Curation Options

You can configure your default collection strategy in **Settings** → **Media Management** (**Default Library Curation & 1G1R Strategy**), and override or customize those settings when adding or editing any individual platform:

### 1. Collection Strategy
Controls how Controllarr de-duplicates regional releases and variants across the platform catalog:

* **`1G1R (1 Game 1 ROM)`**: Evaluates all released retail dumps for a title against your region hierarchy and monitors only **one** preferred released version per game (or **one per monitored region** when the *Keep 1 Per Monitored Region* checkbox is enabled).
* **`Completionist (All Revisions, Regions & Variants)`**: Disables de-duplication. Controllarr tracks and monitors all available revisions, regional releases, prototypes, betas, demos, and variants in the catalog.

> [!IMPORTANT]
> **Demos, Prototypes & Betas Are Never Considered for 1G1R**  
> Pre-release builds—including **Demos, Prototypes (`Proto`), Betas, Samples, Promos, Previews, and Kiosk builds**—are strictly excluded from 1G1R selection and automatic monitoring. 1G1R always selects a released retail version. If a title only exists as an unreleased prototype or demo, it is skipped in 1G1R mode and only tracked in Completionist mode (or if manually toggled via the Versions modal).

---

### 2. Preferred Revision (1G1R)
Determines which retail ROM revision Controllarr prioritizes when multiple released revisions exist in 1G1R mode:

* **`Initial / First Released Version (Rev 0 / v1.0)`**: Prioritizes the initial retail launch dump (`Rev 0` / `v1.0`).
* **`Highest / Latest Revision (Rev A, Rev 1, v1.1+)`**: Prioritizes late-stage bug-fix revisions and updated retail ROM dumps.

*(Note: Even if your global default strategy in **Settings → Media Management** is set to **Completionist**, you can still configure your default 1G1R Revision and Per-Region preferences so any platform overridden to 1G1R inherits your preferred defaults).*

---

### 3. Automatic Platform-Aware Compression (`Enable Compression`)
Instead of requiring manual container format selection per console, Controllarr provides a single **`Enable Compression`** checkbox when adding or editing a platform:

* **Unchecked**: Leaves imported ROMs and disc images in their native uncompressed format (`.nes`, `.sfc`, `.gba`, `.iso`, `.bin/.cue`).
* **Checked**: Automatically compresses files using the canonical lossless format appropriate for that platform:
  * **Optical Disc Systems (PS1, PS2, Sega CD, Saturn, Dreamcast, TurboGrafx-CD, 3DO, CD-i, Neo Geo CD)**: Converts to **`.chd`** via `chdman`.
  * **GameCube & Wii**: Converts to **`.rvz`** via `dolphin-tool`.
  * **Cartridge & Handheld Systems**: Repacks into canonical **`.zip`** archives.

---

## Platform Details Version Grouping

In **1G1R Mode**, all regional revisions, alternate dumps, prototypes, and betas of a game within a region are consolidated into a single clean row per game on the Platform Details page (`/platforms/:titleSlug`):

1. **Consolidated Primary Row**: Displays the clean game title, its release year, and the file status of the selected 1G1R retail winner.
2. **Clickable Versions Badge (`N versions`)**: Whenever multiple versions (e.g., `Rev 1`, `Beta`, `Proto`, `Alt`) exist for a game, a clickable badge (such as `3 versions`) appears next to the title. Clicking the badge opens the **Game Versions Modal**, where you can inspect every known dump, check which version is currently downloaded, and manually toggle monitoring on any specific revision.
