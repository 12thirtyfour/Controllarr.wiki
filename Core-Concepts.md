# Core Concepts & Curation

Controllarr is engineered specifically for video game collections, which differ fundamentally from movies, music, or television series. This guide explains Controllarr's core domain models, flexible collection strategies (**1G1R** and **Completionist**), regional hierarchy, and unified naming architecture.

For step-by-step configuration of UI curation options, see **[1G1R & Curation Modes](1G1R-and-Curation-Modes)** and **[Supported Platforms & Regional Model](Supported-Platforms)**.

---

## 1. UI Navigation & Platform Routes

Controllarr's web interface organizes video game systems under platform management routes:

* **`/platforms`**: Platform Index view listing all added console systems, authentic hardware photographs (by Evan-Amos), statistics, and global system health.
* **`/platforms/:titleSlug`**: Platform Details view for an individual console, add-on, or handheld (e.g., `/platforms/nes`, `/platforms/fds`, or `/platforms/genesis`), featuring an oversized 70%-opacity hardware backdrop in the header and collapsible regional sections.
* **`/patcher` (Library → ROM Patcher)**: Dedicated ROM Patcher interface for applying cryptographic hash-gated `.ips`, `.bps`, and `.xdelta` patches to base ROMs. When a patched ROM matches an item in your library, Controllarr automatically triggers the standard import flow.
* **`/settings/collection`**: Dedicated **Collection Settings** page for configuring default collection strategy (1G1R or Completionist), 1G1R scope, revision preferences, unofficial content defaults, and drag-and-drop region ordering.

---

## 2. Flexible Collection Curation: 1G1R & Completionist

In retro gaming, single titles frequently had dozens of distinct releases: regional versions (USA, Europe, Japan, Australia), bug-fix revisions (`Rev A`, `Rev 1.1`, `Rev 1.2`), promotional demos, pre-release prototypes, and alternate language translations.

Controllarr lets you choose the exact curation model you want globally (in **Settings → Collection Settings**) or per platform:

* **`1G1R (1 Game 1 ROM)`**: Evaluates all released retail dumps against your prioritization rules and selects a single winning retail ROM—either **`Per Game`** (1 ROM across the entire console) or **`Per Region`** (1 ROM inside each monitored region). In the Platform Details table, 1G1R mode displays only the single winning retail ROM row per game.
* **`Completionist (All Revisions, Regions & Variants)`**: Tracks and monitors all documented revisions, regional variants, prototypes, betas, demos, and aftermarket dumps without de-duplication. In the Platform Details table, Completionist mode groups all versions of a game under a single primary row with an expandable **`+N versions`** button (`+X versions` / `Hide versions`) so you can expand all versions on demand.
* **Strict Retail-Only Rule for 1G1R**: Pre-release builds—including **Demos, Prototypes (`Proto`), Betas, Samples, Promos, Previews, and Kiosk builds**—are **never** considered for 1G1R selection or monitoring.

### Revision Preference (1G1R)
* **`Newest / Latest Revision (Rev A, v1.1, v1.2)`**: Favors late retail releases that fix bugs or improve performance.
* **`Original Retail Release (Rev 0 / v1.0)`**: Favors original launch retail releases for speedrunners or historical purists.
* **`Pinned Version / Tag`**: Pins a specific revision identifier or tag string across the platform.

---

## 3. The HTGDB 10-Region Model, Strict DAT/DB Assignment & Drag-and-Drop Ordering

Controllarr partitions platform catalogs following the **Hardware Target Game Database (HTGDB)** 10-region sorting structure (plus **BIOS**):

1. **BIOS** (`0`) — System firmwares, boot ROMs & verification matrix (strictly isolated to the specific console, add-on, or handheld)
2. **US** (`1`) — North America retail releases, `(World)` sets, and US-inclusive multi-region titles
3. **EUR** (`2`) — Europe retail releases
4. **JPN** (`3`) — Japan retail releases (automatically resolves regional console names such as *Famicom*, *Super Famicom*, *Mega Drive*, and *PC Engine*)
5. **Other Regions** (`4`) — Exclusive non-US/EUR/JPN territories (e.g., `Australia`, `Brazil`, `Canada`, `Korea`, `China`, `Taiwan`, `Asia`) and strict fallback for unregionalized/unverified titles
6. **Unlicensed** (`8`) — Commercial and historical unlicensed releases (`(Unl)`, Tengen, Camerica, Wisdom Tree, Color Dreams, Sachen)
7. **Aftermarket & Homebrew** (`5`) — Unified region for modern homebrew and aftermarket physical/digital releases (preserving distinct `Aftermarket` and `Homebrew` version badges)
8. **Translations** (`9`) — Fan-translated ROMs and community localization builds (Hash-gated)
9. **ROM Hacks** (`6`) — Community ROM hacks and gameplay modifications (Hash-gated)
10. **Utilities** (`7`) — Test, aging, diagnostic, sound-test, and calibration cartridges/discs
11. **Books, Magazines, and Samplers** (`8`) — Electronic periodicals, comics, reference titles, and sampler discs (`Interactive CD Sampler`, `PlayStation Underground`, `Famitsu Wave`), grouping monthly/numbered issues under one primary title with individual releases folded as **`Issue ...`** versions

### Strict DAT/DB-Only Region Assignment & Cross-DB Fallback
Controllarr assigns regions strictly from authoritative DAT/DB metadata — **zero heuristic guessing** from language tags (`(Ja)`, `(En,Fr,De)`), unparenthesized title substrings, or GameTDB `gameId` characters:
* **HTGDB / SMDB Priority**: When a verified ROM matches a SmokeMonster HTGDB/SMDB manifest entry, Controllarr honors its authoritative folder/category region classification first.
* **Cross-DB Fallback**: If HTGDB does not cover a platform or lacks an explicit region for a hash (e.g., Nintendo Switch), Controllarr automatically falls back via cross-DB hash matching to the next verification database's explicit region metadata (`DatEntry.Region`, Logiqx XML `<region>` / `<release region>`, ClrMamePro `region`, or parenthesized DAT region tags in No-Intro, Redump, NSWDB, or TOSEC).
* **Strict Default**: If no verification database provides an explicit region, entries default strictly to **Other Regions** rather than guessing `US` or fabricating `(World)`.

### Beta, Prototype & Revision Pairing
Pre-release builds (**Betas**, **Prototypes (`Proto`)**, **Demos**, **Samples**, and **Revisions**) are paired directly with their parent retail ROM inside its geographic region as versions rather than being placed into a separate pre-release region.

### Customizing Region Order
In **Settings → Collection Settings → Platform Region & Section Ordering (Drag & Drop)**, you can drag and drop these sections into any order. Your custom order controls both:
* The top-to-bottom display order of sections on every **Platform Details** page.
* The regional tie-breaking priority used by the **1G1R** engine.

---

## 4. Dedicated Hardware Add-On Consoles & Strict BIOS Isolation

Controllarr treats hardware add-ons as **distinct first-class platforms** rather than mixing their catalogs or BIOS files into the base console:
* **Famicom Disk System (`fds`)** is distinct from the **NES (`nes`)** (`disksys.rom` appears only under Famicom Disk System).
* **Sega CD (`segacd`)** and **Sega 32X (`32x`)** are distinct from the **Sega Genesis (`genesis`)**.
* **TurboGrafx-CD (`tgcd`)** is distinct from the **TurboGrafx-16 (`tg16`)**.
* **Atari Jaguar CD (`jaguarcd`)** is distinct from the **Atari Jaguar (`jaguar`)**.
* **Satellaview (`satellaview`)**, **Super Game Boy (`sgb`)**, and **Nintendo 64DD (`64dd`)** each maintain their own isolated BIOS definitions.

---

## 5. Unified Library Path & ROM Naming Format

In **Settings → Media Management**, Controllarr provides a single unified **Library Path & ROM Naming Format** field (defaulting to `{Platform}/{Region}/{Game Title}`). Use forward slashes (`/`) to define folder hierarchy and click `?` to insert console, region, and game variables or select a full-path preset:

### Preset Path Templates
* `{Platform}/{Region}/{Game Title}` → `Nintendo Entertainment System/USA/Super Mario Bros. (USA) (Rev 1)`
* `{Platform Short}/{Region Code}/{Game CleanTitle} ({Release Year})` → `NES/US/Super Mario Bros (1985)`
* `{Platform}/{Game Title}/{Game Title}` → `PlayStation/Final Fantasy VII (USA) (Disc 1)/Final Fantasy VII (USA) (Disc 1)`
* `{Manufacturer}/{Platform}/{Region}/{Game Title}` → `Nintendo/Nintendo Entertainment System/USA/The Legend of Zelda (USA) (Rev 1)`

### Supported Console, Region & Game Variables

| Variable | Category | Example Output |
|---|---|---|
| `{Platform}` | Platform | `Nintendo Entertainment System` |
| `{Platform Short}` | Platform | `NES` |
| `{Manufacturer}` | Platform | `Nintendo` |
| `{Platform Year}` | Platform | `1985` |
| `{Region}` | Region | `US`, `EUR`, `JPN`, `Other Regions` |
| `{Region Code}` | Region | `US`, `EUR`, `JPN`, `OTHER` |
| `{Game Title}` | Game & ROM | `The Legend of Zelda (USA) (Rev 1)` |
| `{Game CleanTitle}` | Game & ROM | `The Legend of Zelda` |
| `{Release Year}` | Game & ROM | `1986` |
| `{Version}` | Game & ROM | `Rev 1` |
| `{Disc}` | Game & ROM | `Disc 1` |
| `{Original Title}` | Original Dump | `Legend of Zelda, The (USA) (Rev 1)` |
| `{Original Filename}` | Original Dump | `Legend of Zelda, The (USA) (Rev 1).nes` |

---

## 6. Library Hygiene & Automated Workflow Behaviors

* **Pure Game Filtering**: Non-game catalog entries, placeholder markers (such as `@Place SPC Pack Here`), test dumps, and utility packs are automatically filtered out during DAT catalog ingestion so that only genuine playable games populate your platform libraries.
* **Precise Partial Date Representation**: If release metadata lacks exact day or month precision, Controllarr populates and displays only the confirmed accuracy (e.g., `1994` or `Nov 1994`) rather than falsifying dates to `Dec 31`.
* **Automatic Platform Folder Creation**: Adding a new platform automatically creates its designated directory structure on disk immediately upon confirmation.
* **Streamlined Platform Dialogs**: The obsolete TV "Cutoff Unmet" option has been removed from platform addition dialogs.
* **Comprehensive Full Console Monitoring**: Toggling full console monitoring marks all regional and unofficial sections—including Unlicensed, ROM Hacks & Translations, and Homebrew & Aftermarket—as monitored.
