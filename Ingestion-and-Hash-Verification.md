# Ingestion & Cryptographic Hash Verification

Controllarr's ingestion pipeline is built on strict data integrity. Unlike standard media managers that rely purely on filename regex matching, Controllarr validates game ROMs and disc images against canonical preservation hash databases.

---

## 1. Canonical Preservation Databases & Local DAT/SMDB Import

Controllarr incorporates checksum schemas from the primary preservation authorities:

* **[No-Intro](https://www.no-intro.org/)**: Standard for cartridge-based and handheld systems (NES, FDS, SNES, Satellaview, Genesis, 32X, Master System, Game Gear, N64, 64DD, Game Boy, GBC, GBA, NDS, 3DS, PS Vita, Virtual Boy, TurboGrafx-16 / SuperGrafx, Atari 2600/7800/Lynx/Jaguar, Neo Geo Pocket / Color, WonderSwan / Color).
  * **3-Way ROM Encryption Preference & Encrypted Version Grouping (`NDS` & `3DS`)**: For Nintendo DS and Nintendo 3DS, Controllarr includes both **Decrypted** (`Nintendo - Nintendo DS (Decrypted).dat`, `Nintendo - Nintendo DSi (Decrypted).dat`, `Nintendo - Nintendo 3DS (Decrypted).dat`, `Nintendo - New Nintendo 3DS (Decrypted).dat`, and `Nintendo - Nintendo 3DS (Digital).dat`) and **Encrypted** ROM versions grouped under each parent game (just like `(Beta)`, `(Proto)`, and `(Rev 1)` versions), and presents a **ROM Encryption Preference** select dropdown (`Not Encrypted (Decrypted)` [default], `Encrypted`, or `Both (Encrypted & Not Encrypted)`) in the Add/Edit Platform modal exclusively for platforms with both encrypted and decrypted collections (`nds` and `3ds`).
* **[Redump](http://redump.org/)**: Standard for optical disc systems (PS1, PS2, PS3, PSP, Saturn, Dreamcast, GameCube, Wii, Wii U, Sega CD, TurboGrafx-CD, Jaguar CD, Neo Geo CD, Xbox, Xbox 360).
* **[SmokeMonster HTGDB / SMDB](https://github.com/SmokeMonsterPacks/EverDrive-Packs-Lists-Database)**: Automatically syncs Hardware Target Game Database tab-delimited `SHA-256` / `SHA-1` / `MD5` / `CRC32` manifests (`EverDrive Pack SMDBs/*.txt`) for flash carts, ODEs, and FPGA cores across 22 console and handheld systems (including NeoSD for SNK Neo Geo).
* **[FinalBurn Neo (`FBNeo`) & Redump Neo Geo CD](https://github.com/libretro/libretro-database)**: Canonical verification for **SNK Neo Geo** home console (AES/MVS `.zip` / `.neo` and Neo Geo CD `.chd` / `.cue`) releases.
* **[NSWDB (`nswdb.com`)](http://nswdb.com/xml.php)**: Public XML catalog for **Nintendo Switch** cartridge releases (`CRC32`, `TitleID`, region, and revision).
* **[TOSEC (The Official Sector Extended Collection)](https://www.tosecdev.org/)**: Standard for homebrew, educational software, firmware, and alternate revisions.

### Local DAT & SMDB Import & Scheduled Daily Catalog Auto-Updates (`Settings -> Metadata`)
In addition to online Libretro / No-Intro / Redump / SmokeMonster SMDB / NSWDB syncs, you can import local **Logiqx XML `.dat`**, **ClrMamePro `.dat`**, and **SmokeMonster HTGDB `.txt` / `.smdb`** files directly from **Settings → Metadata** (via browser file upload or server path) into the local `DatFiles` and `DatEntries` database tables. Each catalog is stored as its own `DatFile` record so updates replace only that specific catalog in-place, while Controllarr automatically cross-references all active databases by cryptographic hash (`SHA-256`, `SHA-1`, `MD5`, `CRC32`) and canonical release key (`Region + Normalized Title + Revision`) so duplicates are never populated in platform libraries.

* **Scheduled Daily DAT & SMDB Auto-Update (`UpdateDatCatalogsCommand`)**: Controllarr runs a daily scheduled background task (`Update Dat Catalogs`, every 24 hours) that pulls the latest `No-Intro`, `Redump`, `TOSEC`, `SmokeMonster HTGDB/SMDB`, and `NSWDB` snapshots for all platforms in your library, updates `DatFiles` / `DatEntries` in-place, and refreshes each platform's game list so newly dumped revisions, fan translations, and aftermarket releases appear automatically. You can also trigger an immediate sync from **System → Tasks** or by clicking **"Sync Online DAT & SMDB Catalogs Now (Daily Scheduled)"** in **Settings → Metadata**.

---

## 2. Checksum Calculation & Automated Download Hash Gate (`CRC32`, `MD5`, `SHA-1` & `SHA-256`)

When a file is ingested (either via automated download client grab or Interactive Manual Import):

1. **Hash Generation**:
   * Controllarr computes **CRC32**, **MD5**, **SHA-1**, and **SHA-256** hashes for the ROM data (`UnmanagedDiskScanner`), including zero-extraction `.zip` central directory inspection.
2. **Catalog Cross-Referencing & Automated Queue Hold**:
   * Hashes are compared against Controllarr's cross-referenced `DatEntries` cache (`DatCacheService`).
   * **Verified Match**: Controllarr confirms the canonical `Series` (`Platforms`) and `Episode` (`Games`), exact revision, and region, and proceeds with post-processing.
   * **Unverified Automated Download (`VerifiedRomHashSpecification`)**: If an automated download finishes and its checksum does not match any verified No-Intro, Redump, TOSEC, NSWDB, or SmokeMonster SMDB entry, Controllarr automatically holds the download in the **Activity Queue** with an `Unverified ROM Hash` warning so you can inspect and manually approve or reject it.
3. **Strict Hashless Rejection & DAT/DB-Only Region Assignment**:
   * Hashless and `[nodump]` entries are rejected at DAT parsing, caching, and catalog ingestion. All library scans and imports (`UnmanagedDiskScanner`, `VerifiedRomHashSpecification`) require a meaningful cryptographic hash match against active DAT/SMDB databases (zero filename-only auto-matching).
   * Region placement pulls strictly from authoritative DAT/SMDB metadata (HTGDB/SMDB first, falling back to the next verification database such as No-Intro, Redump, NSWDB, or TOSEC via hash cross-referencing) with **zero heuristic guessing**; unregionalized/unverified entries fall back strictly to **Other Regions**.
4. **Status Badging**:
   * 🟢 **Verified (Green)**: 100% byte-accurate match with official No-Intro/Redump/SMDB DATs.
   * 🟡 **Unverified / Alternate (Yellow)**: Valid playable ROM, but with a checksum not yet in official DATs (e.g. good homebrew, alternate translation, or undocumented revision).
   * 🔴 **Bad Dump / Corrupted (Red)**: Known bad dump or truncated file (flagged by No-Intro/Redump with `[b]`).

---

## 3. Ingesting & Repackaging Compressed Archives & Multi-ROM Collections

Controllarr respects both global (`Settings -> Collection -> Compression / Archive Handling`) and per-platform (`PreferredArchiveFormat`) archive preferences during ROM import:

* **Multi-ROM Collection Archives (`@NES2.0.zip`, `1G1R.zip`, Platform Packs)**: When scanning directories containing full collection archives, Controllarr's `UnmanagedDiskScanner` inspects entry headers via central directory traversal and surfaces individual `ManualImportItem` entries for each ROM inside using `${zipPath}#${entryName}` notation. Users can select and import specific games from within an archive without unpacking the entire collection beforehand; Controllarr automatically extracts each chosen ROM to an isolated temporary file and imports it cleanly into the library. Clicking **"Refresh & Scan ROMs"** on a platform library folder will also automatically detect and extract collection archives into valid game ROMs.
* **Single-Game Archives & Multi-Track Disc Images**: Archives containing a single game ROM or multi-track optical disc cues (`.cue`, `.gdi`, multi-track `.bin`) are detected and surfaced as unified game entries.
* **Recursive Nested `.zip` / `.7z` / `.rar` Extraction & Solid `.7z` Support**: Multi-level nested archives (`.zip`, `.7z`, `.rar`), solid `.7z` streams, and Deflate64/LZMA/BZip2/ZIP64 `.zip` variants are unpacked cleanly across disk scanning, library import, and manual import (`ArchiveRepackService`).
* **Zero-Decompression `.7z` / `.rar` Header CRC32 Verification**: When inspecting `.7z` or `.rar` archives during disk scanning (`UnmanagedDiskScanner`), if the archive header CRC32 uniquely matches a verified DAT entry carrying SHA-1/MD5/SHA-256 metadata, verification completes immediately without decompressing the archive payload twice.
* **Same-Volume Atomic Staging & Variant Collision Protection**: Pre-move extraction, `.zip` repacking, and `.chd`/`.rvz` compression stage inside a temporary `.controllarr_stage_*` directory on the destination volume (`RomFileMovingService`), while distinct ROM variants sharing a cleaned title are automatically disambiguated by revision/hash tags so they never overwrite each other.
* **Non-Blocking Background Streaming Library Import (`SmartLibraryImportCommand`)**: Hash-first **Scan & Import** runs asynchronously via `/api/v5/import/smart/jobs` with live progress, cancellation, dismissal, and automatic platform refresh—users can leave `/add/import` immediately while verified ROMs appear in their library as they are hashed. Optional **Preview Only** dry runs cache their scan result server-side under a `ScanId` (30-minute TTL, max 5 cached scans) so clicking **Import** reuses the preview with zero rescanning. Multi-game `.zip`/`.7z`/`.rar` packs stream/extract in a single pass with ZIP central-directory `CRC32` duplicate/unverified fast-skipping and bounded parallel loose-file hashing (`2–4` workers).
* **Extract Archives (`Extract`)**: Automatically extracts `.zip` archives (`ArchiveExtractionService`) into clean uncompressed ROM files upon import.
* **Keep / Repackage as Single-ROM `.zip` (`Keep` / `zip`)**: Automatically repackages uncompressed cartridge ROMs into clean single-file `.zip` archives (`ArchiveRepackService`) while leaving optical disc formats untouched.
* **BIOS Archive Verification**: When downloading or scanning compressed BIOS archives (`.zip`, `.gz`, `.7z`), Controllarr inspects inside the archive to compute the uncompressed payload's MD5 and SHA-1 checksums, extracting the raw BIOS file to its canonical uncompressed name rather than rejecting the archive due to container hash mismatches.

---

## 4. Recursive Folder Ingestion & Region Isolation

When adding a library root folder (`/add/import`) or executing an Interactive Import:
* **Region & Bucket Folder Isolation**: Regional directories (`USA`, `Europe`, `Japan`, `World`, `Asia`, `No-Intro`, `Redump`, `1G1R`, `Packs`, etc.) are recognized as organization buckets and are never falsely presented as standalone platforms.
* **Platform Autodetection**: Controllarr autodetects the platform for each file or directory by querying cryptographic hashes against active DAT catalogs (`DatCacheService.FindPlatformByHash`), evaluating platform-exclusive file extensions (`.nes`, `.sfc`, `.z64`, `.gba`, `.3ds`, `.md`, etc.), or inspecting directory and collection package tags.
* **Non-Game File Filtering**: Video and non-game files (`.mkv`, `.mp4`, `.avi`, `.txt`, `.nfo`, etc.) are completely filtered from the media pipeline.

---

## 5. Header Detection & Stripping

Legacy backup units (such as Super Magicom, Wild Card, or Doctor V64) frequently prepended 16-byte or 512-byte hardware copier headers to ROM files:

* **NES**: Distinguishes between obsolete iNES headers, clean PRG/CHR dumps, and modern **NES 2.0** extended mapper headers.
* **SNES**: Automatically detects and removes 512-byte copier headers (e.g., SMC headers) to ensure ROMs conform to No-Intro standards and run accurately on modern flash carts and FPGA cores.
* **N64**: Automatically detects byte-swapped formats (`.v64` little-endian vs. `.z64` big-endian) and normalizes them into native big-endian `.z64`.

---

## 6. Disc Image Compression (`chdman` & `dolphin-tool`) & Multi-Disc `.m3u` Playlists

Optical disc games (`.bin`/`.cue`, `.gdi`, or raw `.iso`) take up immense disk space. When compression (`ConvertDiscs` or platform `chd`/`rvz`) is enabled, Controllarr's `DiscCompressionService` automatically converts disc images during import:

### CHDMAN (`.chd`)
* Converts CD/DVD images (PS1, PS2, Sega CD, Saturn, Dreamcast, TurboGrafx-CD) into compressed, single-file **MAME CHD (Compressed Hunks of Data)** format and removes the raw source `.bin`/`.cue`/`.iso` files after verification.
* **Lossless**: Preserves 100% of CD audio tracks, subchannel data, and disc sectors, reducing size by **40%–60%**.

### Dolphin-Tool (`.rvz`)
* Converts raw GameCube and Wii `.iso`/`.gcm` dumps into modern **RVZ (Lossless Dolphin format)**, reducing size by **50%–70%**.

### Automated Multi-Disc `.m3u` Playlist Generation
* Whenever a multi-disc game (`(Disc 1)`, `(Disc 2)`, etc.) is imported into a platform directory, Controllarr automatically generates and updates a clean `<Game Title>.m3u` playlist referencing all present discs in order for seamless disc swapping in RetroArch, MiSTer, and Batocera.

---

## 7. Sidecar Battery Save & Patch File Mobility

When organizing, moving, or renaming a ROM release (`EpisodeFileMovingService` + `SidecarSaveService`):
* Controllarr automatically detects and moves/copies sidecar battery saves, states, and soft-patches (`.srm`, `.sav`, `.eep`, `.fla`, `.sra`, `.state`, `.ips`, `.bps`, `.ups`) alongside the parent ROM, renaming them to match the new ROM filename stem so you never lose in-game progress.

---

## 8. Priority-Cascading Metadata Scrapers & EmulationStation `gamelist.xml` Export

In **Settings → Metadata**, you can configure priority order (`1..4`), API rate-limit fail-safes (`MaxRequestsPerMinute` + automatic cooldown on HTTP 429/403/503), credentials, and per-scraper artwork checkboxes (`PublishingMetadata`, `BoxArt2d`, `BoxArt3d`, `Screenshots`, `TitleScreens`, `ClearLogos`, `VideoPreviews`, `ManualsPdf`) for **ScreenScraper.fr**, **IGDB (Twitch Developer API)**, **TheGamesDB (TGDB)**, and **Libretro Thumbnails & LaunchBox Community DB**.

When a ROM is imported (`EpisodeImportedEvent`), `GameMediaAssetService` cascades through enabled scrapers in Priority order to complete any missing assets under `<Platform Path>/media/{box2d,box3d,screenshots,titlescreens,marquee,videos,manuals}/<RomStem>.<ext>` without overwriting existing files, and updates `<Platform Path>/gamelist.xml`.

---

## 9. Cryptographic Hash-Gated Romhack & Translation Patching Pipeline (`.ips`, `.bps`, `.xdelta` / `VCDIFF`)

Controllarr includes a native, zero-dependency patching engine (`RomPatchingService`) that applies fan translation and ROM hack patches onto verified retail base ROMs without modifying your clean retail 1G1R files:

* **Supported Patch Formats**:
  * **`.ips` (`PATCH...EOF`)**: Standard International Patching System records, including `RLE` (Run-Length Encoding) records and 3-byte post-`EOF` truncation/extension records.
  * **`.bps` (`BPS1`)**: Beat Patching System with variable-length integer encoding (`SourceRead`, `TargetRead`, `SourceCopy`, `TargetCopy`) and strict 12-byte footer CRC32 verification (`sourceCrc32`, `targetCrc32`, and `patchCrc32`).
  * **`.xdelta` / `.vcdiff` (`\xD6\xC3\xC4\x00` RFC 3284)**: VCDIFF delta decoding (`ADD`, `RUN`, and `COPY` instructions with dual near/same address caches) and `VCD_ADLER32` window checksum verification.
  * **`.zip` Patch Bundles**: Automatically inspects and extracts `.ips`, `.bps`, `.xdelta`, or `.vcdiff` patches bundled inside `.zip` archives.
* **Non-Destructive Retail Base ROM Resolution**:
  * When a patch is ingested (either automatically during download/folder import via `DownloadedGamesImportService` or manually via **Library → ROM Patcher** (`/rom-patcher`) or the direct patch button on any Game Row / `POST /api/v3/gamemetadata/patches/apply`), Controllarr locates the matching clean retail 1G1R base ROM in the platform library (matching `.bps` `sourceCrc32` first, then normalized title stem).
  * The original retail ROM file is **never modified**. Instead, Controllarr writes the newly patched ROM copy into `<Platform Path>/ROM Hacks/<Title>.<ext>`, cross-references the resulting `CRC32`, `MD5`, `SHA-1`, and `SHA-256` hashes against `IDatCacheService` (e.g., SmokeMonster SMDB / TOSEC hacks & translations catalogs), and registers the game under the platform's **ROM Hacks (`Region 6`)** section.

---

## 10. Automatic Corrupt Archive Recovery & Library Triage

* **Automatic Corrupt Archive Recovery**: During disk scans (`UnmanagedDiskScanner` + `DiskScanService`), archives with unreadable or truncated payloads (such as corrupt `.zip` headers or central directories) are flagged without caching broken hashes. Controllarr safely deletes the corrupt archive inside the platform folder, evicts stale hash cache entries, and automatically queues a `GameSearchCommand` to download a replacement for any matching monitored missing game.
* **Library Triage Drawer & Global Health Banner**: Open **Library Triage** from any Platform Details page (or via the global Library Index triage banner) to inspect unmapped files inside platform folders, categorized as **Misfiled** (cross-platform DAT hash match), **Duplicate**, **Corrupt**, or **Unverified**, with bulk and per-file **Move to Platform**, **Delete**, and **Ignore** actions.
* **Supplemental Verifiable DATs**: Secondary `TOSEC`, `Libretro DAT`, and **MAME Software List** (46 XML catalogs) feeds are ingested alongside primary `No-Intro`/`Redump` DATs with zero-duplicate title gating so every verifiable game and version is tracked.
* **Library Integrity (Bit-Rot) Verification**: Runs monthly in the background—or on demand via the **Verify Integrity** action on any Platform Details page—to re-hash stored ROMs and detect silent file corruption.
