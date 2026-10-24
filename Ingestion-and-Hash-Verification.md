# Ingestion & Cryptographic Hash Verification

Controllarr's ingestion pipeline is built on strict data integrity. Unlike standard media managers that rely purely on filename regex matching, Controllarr validates game ROMs and disc images against canonical preservation hash databases.

---

## 1. Canonical Preservation Databases & Local DAT/SMDB Import

Controllarr incorporates checksum schemas from the primary preservation authorities:

* **[No-Intro](https://www.no-intro.org/)**: Standard for cartridge-based systems (NES, SNES, Genesis, N64, Game Boy, GBA, NDS). Catalogs clean, byte-for-byte authentic ROM dumps.
* **[Redump](http://redump.org/)**: Standard for optical disc systems (PS1, PS2, Saturn, Dreamcast, GameCube, Wii, Sega CD). Focuses on accurate disc images, cue sheets, and sector tracks.
* **[SmokeMonster HTGDB / SMDB](https://github.com/SmokeMonsterPacks/EverDrive-Packs-Lists-Database)**: Hardware Target Game Database tab-delimited SHA-256 / SHA-1 / MD5 / CRC32 manifests for flash carts and FPGA cores.
* **[TOSEC (The Official Sector Extended Collection)](https://www.tosecdev.org/)**: Standard for homebrew, educational software, firmware, and alternate revisions.

### Local DAT & SMDB Import (`Settings -> Metadata Sources`)
In addition to online Libretro / No-Intro / Redump / HTGDB syncs, you can import local **Logiqx XML `.dat`**, **ClrMamePro `.dat`**, and **SmokeMonster HTGDB `.txt` / `.smdb`** files directly from **Settings → Metadata Sources** (via browser file upload or server path) into the local `DatFiles` and `DatEntries` database tables.

---

## 2. Checksum Calculation: CRC32, MD5, SHA-1 & SHA-256

When a file is ingested (either via automated download client grab or Interactive Manual Import):

1. **Hash Generation**:
   * Controllarr computes **CRC32**, **MD5**, **SHA-1**, and **SHA-256** hashes for the ROM data (`UnmanagedDiskScanner`).
2. **Catalog Cross-Referencing**:
   * Hashes are compared against Controllarr's local `DatEntries` cache (`DatCacheService`).
   * If a match is found, Controllarr confirms the title, exact revision, region, and high-confidence verified dump status.
3. **Status Badging**:
   * 🟢 **Verified (Green)**: 100% byte-accurate match with official No-Intro/Redump/SMDB DATs.
   * 🟡 **Unverified / Alternate (Yellow)**: Valid playable ROM, but with a checksum not yet in official DATs (e.g. good homebrew, alternate translation, or undocumented revision).
   * 🔴 **Bad Dump / Corrupted (Red)**: Known bad dump or truncated file (flagged by No-Intro/Redump with `[b]`).

---

## 3. Ingesting & Repackaging Compressed Archives

Controllarr respects both global (`Settings -> Collection -> Compression / Archive Handling`) and per-platform (`PreferredArchiveFormat`) archive preferences during ROM import:

* **ZIP Central Directory Inspection**: For `.zip` files during Manual Import, Controllarr inspects the central directory header to retrieve the CRC32 and stream hashes of contained ROMs *without* extracting the archive to disk.
* **Extract Archives (`Extract`)**: Automatically extracts `.zip` archives (`ArchiveExtractionService`) into clean uncompressed ROM files upon import.
* **Keep / Repackage as Single-ROM `.zip` (`Keep` / `zip`)**: Automatically repackages uncompressed cartridge ROMs into clean single-file `.zip` archives (`ArchiveRepackService`) while leaving optical disc formats untouched.

---

## 4. Header Detection & Stripping

Legacy backup units (such as Super Magicom, Wild Card, or Doctor V64) frequently prepended 16-byte or 512-byte hardware copier headers to ROM files:

* **NES**: Distinguishes between obsolete iNES headers, clean PRG/CHR dumps, and modern **NES 2.0** extended mapper headers.
* **SNES**: Automatically detects and removes 512-byte copier headers (e.g., SMC headers) to ensure ROMs conform to No-Intro standards and run accurately on modern flash carts and FPGA cores.
* **N64**: Automatically detects byte-swapped formats (`.v64` little-endian vs. `.z64` big-endian) and normalizes them into native big-endian `.z64`.

---

## 5. Disc Image Compression (`chdman` & `dolphin-tool`) & Multi-Disc `.m3u` Playlists

Optical disc games (`.bin`/`.cue`, `.gdi`, or raw `.iso`) take up immense disk space. When compression (`ConvertDiscs` or platform `chd`/`rvz`) is enabled, Controllarr's `DiscCompressionService` automatically converts disc images during import:

### CHDMAN (`.chd`)
* Converts CD/DVD images (PS1, PS2, Sega CD, Saturn, Dreamcast, TurboGrafx-CD) into compressed, single-file **MAME CHD (Compressed Hunks of Data)** format and removes the raw source `.bin`/`.cue`/`.iso` files after verification.
* **Lossless**: Preserves 100% of CD audio tracks, subchannel data, and disc sectors, reducing size by **40%–60%**.

### Dolphin-Tool (`.rvz`)
* Converts raw GameCube and Wii `.iso`/`.gcm` dumps into modern **RVZ (Lossless Dolphin format)**, reducing size by **50%–70%**.

### Automated Multi-Disc `.m3u` Playlist Generation
* Whenever a multi-disc game (`(Disc 1)`, `(Disc 2)`, etc.) is imported into a platform directory, Controllarr automatically generates and updates a clean `<Game Title>.m3u` playlist referencing all present discs in order for seamless disc swapping in RetroArch, MiSTer, and Batocera.

---

## 6. Sidecar Battery Save & Patch File Mobility

When organizing, moving, or renaming a ROM release (`EpisodeFileMovingService` + `SidecarSaveService`):
* Controllarr automatically detects and moves/copies sidecar battery saves, states, and soft-patches (`.srm`, `.sav`, `.eep`, `.fla`, `.sra`, `.state`, `.ips`, `.bps`, `.ups`) alongside the parent ROM, renaming them to match the new ROM filename stem so you never lose in-game progress.

---

## 7. EmulationStation / Batocera / RetroDeck `gamelist.xml` Export

When enabled in **Settings → Metadata**, Controllarr's `GameMediaAssetService` automatically generates a `<Platform Path>/gamelist.xml` manifest whenever a platform is refreshed or a ROM is imported, populating `<path>`, `<name>`, `<desc>`, `<releasedate>`, `<developer>`, `<publisher>`, `<image>`, `<marquee>`, `<video>`, and `<manual>` tags according to your selected media asset toggles.
