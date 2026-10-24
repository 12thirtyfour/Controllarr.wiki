# Core Concepts & Curation

Controllarr is engineered specifically for video game collections, which differ fundamentally from movies, music, or television series. This guide explains Controllarr's core domain models, collection strategies, regional hierarchy, and naming architecture.

For step-by-step configuration of UI curation options, see **[1G1R & Curation Modes](1G1R-and-Curation-Modes)** and **[Supported Platforms & Regional Model](Supported-Platforms)**.

---

## 1. UI Navigation & Platform Routes

Controllarr's web interface organizes video game systems under platform management routes:

* **`/platforms`**: Platform Index view listing all added console systems, authentic hardware photographs (by Evan-Amos), statistics, and global system health.
* **`/platforms/:titleSlug`**: Platform Details view for an individual platform (e.g., `/platforms/nintendo-snes` or `/platforms/sega-genesis`), providing game lists, grouped revision inspection, and custom-ordered regional sections.

---

## 2. The 1G1R (1 Game 1 ROM) Engine

In retro gaming, single titles frequently had dozens of distinct releases: regional versions (USA, Europe, Japan, Australia), bug-fix revisions (`Rev A`, `Rev 1.1`, `Rev 1.2`), promotional demos, pre-release prototypes, and alternate language translations. Storing all of these often leads to massive directory clutter where 80% of your ROMs are unwanted duplicates.

Controllarr implements an advanced **1 Game 1 ROM (1G1R)** strategy engine:

* **Parent/Clone Relationships**: Every game is recognized as a canonical intellectual property (the "Parent Title"), linked to all its regional and revision dumps ("Clones").
* **Single Best Released Version**: When 1G1R mode is active, Controllarr evaluates all available retail releases against your prioritization rules and selects the preferred released version to monitor and keep active.
* **Strict Retail-Only Rule (No Demos, Protos, or Betas in 1G1R)**: Pre-release builds—including **Demos, Prototypes (`Proto`), Betas, Samples, Promos, Previews, and Kiosk builds**—are **never** considered for 1G1R selection or monitoring, even if a title only has a prototype or demo dump. Pre-release dumps remain inspectable in the game's Versions modal or when using the **Completionist** strategy.

### Collection Strategies
* **`1G1R (Single Preferred Region)`**: Keeps a single best released retail ROM across all regions based on your custom region priority list.
* **`1G1R Multi-Region (1 Per Monitored Region)`**: Keeps the single best released retail ROM for each monitored region.
* **`Completionist (All Revisions, Regions & Variants)`**: Tracks and monitors all available revisions, regional variants, prototypes, betas, demos, and dumps without de-duplication.

### Revision Preference
* **`Highest / Latest Revision (Rev A, v1.1, v1.2)`**: Favors late retail releases that fix game-breaking bugs, improve audio/video rendering, or adjust gameplay balance.
* **`Original / Initial Retail Release (Rev 0 / v1.0)`**: Favors original launch retail releases for speedrunners or historical purists.
* **`Pinned Version / Tag`**: Pins a specific revision identifier or tag string across the platform.

---

## 3. The 8-Region Model & Custom Drag-and-Drop Ordering

Controllarr partitions platform catalogs into eight distinct regional and content sections:

1. **USA (NTSC-U)** — Monitored by default
2. **Europe (PAL)** — Monitored by default
3. **Japan (NTSC-J)** — Monitored by default (automatically displays regional console aliases such as *Famicom*, *Super Famicom*, *Mega Drive*, and *PC Engine*)
4. **World / International** — Monitored by default
5. **Other Regions** — Secondary territories (Asia, Korea, China, Taiwan, Brazil, Australia, Canada, Latin America, Spain, France, Germany, Italy, etc.)
6. **Unlicensed** — Commercial and era-authentic unlicensed releases (`(Unl)`, `(Pirate)`, Tengen, Camerica, Wisdom Tree, Color Dreams, Sachen, AVE)
7. **Aftermarket & Homebrew** — Modern indie cartridges and homebrew software (Hash-gated)
8. **Hacks & Translations** — Fan translation patches and ROM hacks (Hash-gated)

*(Note: Pre-release **Prototypes, Betas, and Demos** are grouped as versions under their parent game title rather than occupying a separate region bucket, and are excluded from 1G1R selection).*

### Customizing Region Order
In **Settings** → **Media Management** → **Platform Region & Section Ordering**, you can drag and drop these 8 sections into any order. Your custom order controls both:
* The top-to-bottom display order of regional sections on every **Platform Details** page.
* The regional tie-breaking priority used by the **1G1R** engine.

---

## 4. Directory Layout & Renaming Structure

Controllarr organizes libraries according to the folder and file naming patterns configured in **Settings** → **Media Management**:

```text
{RootFolder}/
  ├── Nintendo Entertainment System/
  │   ├── USA/
  │   │   ├── Super Mario Bros. (USA).nes
  │   │   └── Legend of Zelda, The (USA) (Rev 1).nes
  │   ├── Europe/
  │   ├── Japan/
  │   ├── World/
  │   ├── Other Regions/
  │   ├── Unlicensed/
  │   ├── Aftermarket & Homebrew/
  │   └── Hacks & Translations/
  └── Super Nintendo Entertainment System/
      └── USA/
          └── Chrono Trigger (USA).sfc
```

### Dedicated Add-on Consoles
Unlike general media managers that treat add-on accessories as mere tags, Controllarr treats hardware add-ons as **distinct first-class consoles**:
* **Sega CD** and **Sega 32X** are independent consoles separate from the Sega Genesis.
* **Famicom Disk System** is distinct from the standard NES.
* **PC Engine CD-ROM²** is distinct from the TurboGrafx-16.

Each has its own dedicated directory tree, its own BIOS matrix requirements, and independent collection profiles.

---

## 5. ROM Naming Tokens & Presets

Controllarr features an extensible naming engine in **Settings** → **Media Management** that reformats incoming dumps according to your preferred schema (defaulting to `{Platform Title}/{Region}/{Game Title}`).

### Standard Token Variables

| Token | Description | Example Output |
|---|---|---|
| `{Platform Title}` | Platform name | `Super Nintendo Entertainment System` |
| `{Region}` | Canonical region folder/tag | `USA`, `Europe`, `Japan`, `World` |
| `{Game Title}` | Clean canonical game title | `Legend of Zelda, The` |
| `{Revision}` | Revision identifier | `Rev 1`, `v1.2` |
| `{Languages}` | Language codes | `En,Fr,De` |
| `{Dump Info}` | Verification / dump flags | `[!]` |
| `{Original Title}` | Unmodified release title | `Legend of Zelda, The (USA) (Rev 1)` |
| `{Original Filename}` | Unmodified release filename | `Legend of Zelda, The (USA) (Rev 1).sfc` |
