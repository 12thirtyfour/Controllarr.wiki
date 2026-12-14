# REST API Reference

Controllarr provides a comprehensive RESTful API adhering to the OpenAPI specification. It exposes dual-versioned endpoints across both **`/api/v3`** and **`/api/v5`** for maximum backward compatibility and forward-looking third-party integration.

---

## 1. Authentication

Every API request requires your Controllarr API key (found in **Settings** → **General** → **Security**).

You can pass your API key in two ways:
* **HTTP Header (Recommended)**:
  ```http
  X-Api-Key: your_api_key_here
  ```
* **Query Parameter**:
  ```http
  GET http://localhost:7050/api/v5/platform?apikey=your_api_key_here
  ```

---

## 2. OpenAPI Specification & Interactive Docs

* **v3 OpenAPI Spec**: `http://localhost:7050/api/v3/openapi.json`
* **v5 OpenAPI Spec**: `http://localhost:7050/api/v5/openapi.json`

---

## 3. Core Platform, Game & ROM Endpoints

### 🎮 Console Platforms (`/api/v3/platform`, `/api/v5/platform`)
* `GET /api/v5/platform` (or `GET /api/v3/platform`): List all monitored console platforms, region statistics, total game counts, and collection strategies (`OneGameOneRom`, `OneGamePerRegionPerConsole`, `Archival`).
* `GET /api/v5/platform/lookup?term={query}`: Search the built-in 55+ console, add-on, and handheld catalog as well as individual games across No-Intro, Redump, Libretro, IGDB, TheGamesDB, and ScreenScraper.
* `POST /api/v5/platform`: Add a new console platform (or smart-add a game and its parent platform) to your library.
* `POST /api/v5/platform/import`: Bulk-import existing console platform folders from disk.
* `PUT /api/v5/platform/{id}`: Update platform configuration (e.g., collection strategy, revision preference, `preferredArchiveFormat` compression setting, monitored regions).
* `PUT /api/v5/platform/editor`: Bulk-edit platform settings across multiple consoles.
* `DELETE /api/v5/platform/{id}`: Remove a console platform from your library.

### 🕹️ Games (`/api/v3/game`, `/api/v5/game`)
* `GET /api/v5/game?seriesId={platformId}&seasonNumber={regionNumber}`: Retrieve documented games and revisions for a console platform or specific region.
* `GET /api/v5/game/{id}`: Retrieve metadata, release dates, and wanted status for a specific game entry.
* `PUT /api/v5/game/{id}`: Toggle wanted (`monitored`) state for a game.

### 💾 ROM Files (`/api/v3/romfile`, `/api/v5/romfile`)
* `GET /api/v5/romfile?seriesId={platformId}`: List all ingested ROM files and disc images for a platform.
* `GET /api/v5/romfile/{id}`: Retrieve detailed ROM file metadata, size, verification state, and relative path.
* `DELETE /api/v5/romfile/{id}`: Delete a ROM file from disk and library.

### 🗂️ Metadata Sources, `gamelist.xml` Assets & Local DAT/SMDB Import (`/api/v3/gamemetadata`, `/api/v5/gamemetadata`)
* `GET /api/v3/gamemetadata/sources`: Retrieve enabled metadata providers (`enableNoIntroLibretro`, `enableHtgdbSmdb`, `enableLaunchBox`, `enableIgdb`, `enableScreenScraper`, `enableTheGamesDb`) and credentials.
* `POST /api/v3/gamemetadata/sources`: Save metadata provider configuration and credentials.
* `GET /api/v3/gamemetadata/assets`: Retrieve media asset scraping and `gamelist.xml` generation settings.
* `POST /api/v3/gamemetadata/assets`: Save media asset toggles and trigger `gamelist.xml` synchronization across all platforms.
* `GET /api/v3/gamemetadata/dats`: List all locally cached No-Intro/Redump/TOSEC `.dat` and SmokeMonster HTGDB `.txt`/`.smdb` catalogs in `DatFiles`.
* `POST /api/v3/gamemetadata/dats/import`: Parse and import a local Logiqx XML `.dat`, ClrMamePro `.dat`, or tab-delimited `.txt`/`.smdb` file into `DatFiles` and `DatEntries`.

### 🧩 Platform BIOS Files (`/api/v3/bios`)
* `GET /api/v3/bios`: List all platform BIOS files, expected MD5/SHA-1/CRC32 checksums, and verification status (with strict per-console and per-add-on isolation).
* `POST /api/v3/bios/scan`: Trigger an immediate disk rescan of your BIOS directory.
* `POST /api/v3/bios/download`: Queue and download missing system BIOS files for a platform with real-time Activity Queue and History tracking.

### 🔗 Virtual Symlink Libraries (`/api/v3/virtuallibrary`)
* `GET /api/v3/virtuallibrary`: List configured virtual libraries (`MiSTer`, `RetroArch`, `AnaloguePocket`, `OnionOS`, `Batocera`, `ES-DE`).
* `POST /api/v3/virtuallibrary/{id}/sync`: Synchronize non-destructive symlinks/hardlinks for a virtual library target.

### 📤 SD Card Exporter & Save Sync (`/api/v3/sdcardexport`, `/api/v3/savesync`)
* `GET /api/v3/sdcardexport/profiles`: List available hardware target profiles (MiSTer, Analogue Pocket, OnionOS, GarlicOS, EverDrive, ODEs).
* `POST /api/v3/sdcardexport/start`: Start an SD card export task (supports `IncludeSaves` for automatic native C# `save-file-converter` save conversion across MiSTer, EverDrive, Analogue Pocket, and handhelds).
* `GET /api/v3/sdcardexport/status/{taskId}`: Monitor transfer progress, bytes written, and estimated time remaining.
* `POST /api/v3/savesync/*`: Preview and execute bidirectional save synchronization between your library and an attached SD card or handheld volume.

### 🏆 RetroAchievements (`/api/v3/retroachievements`)
* `GET /api/v3/retroachievements/library`: Retrieve live player completion progress across your game library.
* `POST /api/v3/retroachievements/progress`: Query live unlocked badges and hardcore mastery status for a specific title from `retroachievements.org`.

### 🕹️ Libretro & Game Launcher (`/api/v3/gamelauncher`)
* `GET /api/v3/gamelauncher/settings`: Retrieve Libretro WebAssembly (`EmulatorJS`) and Desktop `RetroArch` configuration and per-platform core mappings.
* `POST /api/v3/gamelauncher/settings`: Save Libretro & Emulation settings.
* `GET /api/v3/gamelauncher/{gameId}`: Resolve launch descriptor, core mapping, and ROM streaming URL for a game.
* `POST /api/v3/gamelauncher/{gameId}/launch`: Launch a game directly in local Desktop `RetroArch` or return its WebAssembly / protocol launch descriptor.

### 🪄 ROM Patcher (`/api/v3/gamemetadata/patches`)
* `POST /api/v3/gamemetadata/patches/apply`: Apply a cryptographic hash-gated `.ips`, `.bps`, or `.xdelta` / `.vcdiff` patch to a base ROM. When the output matches an item in the library, Controllarr runs it through the standard import flow to catalog and link the game.

### ⚡ System Commands (`/api/v3/command`)
* `POST /api/v3/command`: Dispatch background tasks and automation commands:
  * `{"name": "PlatformCollectionSearch", "seriesId": <id>}`: Query indexers specifically for full romsets and complete platform packs.
  * `{"name": "PlatformSearch", "seriesId": <id>}`: Search all monitored games across a platform.
  * `{"name": "EpisodeSearch", "episodeIds": [<id>]}`: Search for a specific game release.
  * `{"name": "UpdateDatCatalogs"}`: Trigger immediate online sync of No-Intro, Redump, TOSEC, SMDB, and NSWDB DAT catalogs.

### ⚙️ Media Management & Naming Settings (`/api/v5/settings/naming`, `/api/v5/settings/mediamanagement`)
* `GET /api/v5/settings/naming`: Retrieve unified path and naming configuration (`standardGameFormat`, `renameGames`, `colonReplacementFormat`, `multiGameStyle`).
* `PUT /api/v5/settings/naming`: Update naming configuration for cartridge, handheld, and disc-based game organization.
* `GET /api/v5/settings/naming/examples`: Generate real-time filename sample previews based on configured naming tokens.
* `GET /api/v5/settings/mediamanagement`: Retrieve file management options (`autoUnmonitorPreviouslyDownloadedGames`, `gameTitleRequired`, `copyUsingHardlinks`, `recycleBin`).
* `PUT /api/v5/settings/mediamanagement`: Update file management and disk handling configuration.

### 📅 Release Schedule iCal Feed (`/feed/v5/calendar/Controllarr.ics`)
* `GET /feed/v5/calendar/Controllarr.ics?apikey={apiKey}`: Subscribe to upcoming and historical game release dates in any iCal-compatible calendar client (`Controllarr Game Release Schedule`).

---

## 4. Database Schema Overview (`controllarr.db`)

Controllarr stores its core domain entities in SQLite (`~/.config/Controllarr/controllarr.db`) or PostgreSQL (`controllarr-main`) using gaming-native table names (migrated automatically in `Migration 242`):

| Table Name | Purpose |
| :--- | :--- |
| `Platforms` | Monitored consoles, add-ons, and handhelds, collection strategies (`1G1R` / `Completionist`), compression preferences, and region hierarchy. |
| `PlatformTranslations` | Localized platform titles and regional console descriptions. |
| `Games` | Canonical game and revision entries per platform and region (`1` US, `2` EUR, `3` JPN, `4` Other Regions, `5` Aftermarket & Homebrew, `6` ROM Hacks, `7` Utilities, `8` Books, Magazines, and Samplers, `9` Translations, `0` Unlicensed). |
| `RomFiles` | Verified ROM and optical disc files on disk (`Size`, `RelativePath`, `VerificationStatus`, `Crc32`, `Md5`, `Sha1`, `Sha256`, `ReleaseGroup`). |
| `PlatformMappings` | Canonical platform and release name alias mappings (`CleanTitle` -> `Platform`). |
| `DatFiles` & `DatEntries` | No-Intro, Redump, TOSEC, Libretro DAT, MAME Software List, and HTGDB/SMDB cryptographic hash (`CRC32`, `MD5`, `SHA1`, `SHA256`) catalog headers and ROM records. |

---

## 5. Code Examples

### cURL: List Monitored Consoles
```bash
curl -X GET "http://localhost:7050/api/v5/platform" \
     -H "X-Api-Key: your_api_key_here" \
     -H "Accept: application/json"
```

### Python: Check BIOS Verification Status
```python
import requests

API_KEY = "your_api_key_here"
BASE_URL = "http://localhost:7050/api/v3"

headers = {
    "X-Api-Key": API_KEY,
    "Accept": "application/json"
}

response = requests.get(f"{BASE_URL}/bios", headers=headers)
bios_entries = response.json()

for entry in bios_entries:
    status_icon = "🟢" if entry["isVerified"] else "🔴"
    print(f"{status_icon} [{entry['platformName']}] {entry['filename']} - Status: {entry['status']}")
```
