# Acquisition & Indexers

Controllarr features an automated 3-way acquisition engine designed to search, score, and grab game releases from multiple distinct distribution networks.

---

## 1. The 3-Way Acquisition Protocol Priority

Unlike media managers limited to Usenet and Torrents, Controllarr natively introduces **Direct HTTPS / Public Archives** as a primary distribution tier:

1. **HTTPS / Direct Download (Internet Archive)**:
   * Direct high-speed streaming downloads from preservation repositories (such as the Internet Archive).
   * Supports S3-style API authentication (`Authorization: LOW accessKey:secretKey`) with automatic anonymous fallback.
   * Reports live download speeds, progress bars, and queued states in **Activity → Queue**, and logs `Grabbed` and `Imported` actions in **Activity → History**.
2. **Usenet (Newznab)**:
   * Rapid retention and clean binary grabs using NZB files.
   * Configured specifically for Console (`1000`) and Misc/ROM (`8000`) categories.
3. **BitTorrent (Torznab)**:
   * Full P2P indexing via Torznab protocol (compatible with Jackett and Prowlarr).

---

## 2. Internet Archive (HTTPS Indexer & Streaming Downloader)

Controllarr includes both an **Internet Archive Indexer** (`InternetArchiveIndexer`) and a native **Internet Archive Download Client** (`InternetArchive`):

### Setup
1. **Indexer**: Go to **Settings** → **Indexers** and click **+** → **Internet Archive**:
   * **Base URL**: Defaults to `https://archive.org`.
   * **Primary Archive URLs**: Paste direct archive item links or identifiers (e.g., `https://archive.org/details/htgdb-gamepacks`). Controllarr queries these archives first directly via the metadata files API to find exact individual ROM files before falling back to global Internet Archive search.
   * **S3 Access Key / Secret Key**: (Optional) Enter your IA S3 keys from `archive.org/account/s3.php` to access restricted collections or increase bandwidth limits.
   * **Require S3 Credentials**: Require valid credentials for acquisition.
   * **Direct API Connection Testing**: Clicking **Test** directly probes Internet Archive metadata and API search endpoints with your configured credentials, avoiding false-positive Usenet category validation errors.
   * **Fail Download Options**: The 3 fail-download security filters (Executables, Potentially Dangerous, and User Defined Extensions) are enabled by default out-of-the-box.
2. **Download Client**: Go to **Settings** → **Download Clients** and click **+** → **Internet Archive**:
   * **Download Path**: Specify the destination folder for downloaded ROM files (defaults to `AppData/downloads`).
   * *Note*: Connection URLs, S3 credentials, and primary archive URLs are automatically sourced from your configured Internet Archive Indexer, eliminating duplicate configuration.

### Search, Ranking & Resilience Behavior
* **Primary Archive Priority Order**: Listed `PrimaryArchiveUrls` are checked first and ranked in strict list order (`#1` > `#2` > ... > global search). Tier 0 combines primary archive manifests, primary collection searches, and platform-scoped global searches so rejected Primary Archive hits never block valid global retail results.
* **Direct File Resolution**: Single-game `advancedsearch.php` hits inspect `/metadata/{id}/files` and resolve to direct `/download/{id}/{file}` URLs instead of `/compress/{id}`.
* **Pre-Download DAT Hash Boost**: Uncompressed, non-collection manifest files whose `crc32`, `sha1`, or `md5` matches `DatCacheService` receive a ranking boost (compressed `.zip`/`.7z`/`.rar` outer hashes and collection packages are excluded, and unmatched entries are never rejected pre-download).
* **Popularity Sorting & Retry Resilience**: Global `advancedsearch.php` queries sort by `downloads desc`, and the Internet Archive download client automatically retries transient HTTP `429`, `502`, `503`, and `504` responses up to 3 times honoring `Retry-After` headers or exponential backoff.

### Live Activity Queue & History Tracking
* Active and queued downloads appear in **Activity** → **Queue** with a protocol badge (`https`, `usenet`, `torrent`), a dedicated **Speed** column before **Progress** and **Time Left**, and live importing stage indicators (`Extracting`, `Verifying`, `Compressing`, `Moving`, `Copying`).
* Multi-game collection `.zip` archives are automatically extracted on import, and each individual ROM is cryptographically verified against the catalog before being moved/renamed into your library.
* Completed imports are logged in **Activity** → **History** with a **Source** column matching **Queue**.
* **Utilities** (BIOS Files, ROM Patcher, Virtual Libraries, SD Card Exporter, etc.) is located directly under **Activity** in the sidebar.

---

## 3. Usenet Indexers (Newznab)

Controllarr supports all Newznab-compatible indexers (such as **NZBgeek**, **DrunkenSlug**, **DOGnzb**, **NZBFinder.ws**, and **nzbplanet**).

### Crucial Category Configuration: `1000` & `8000`
Standard media managers search category `5000` (TV) or `2000` (Movies). In Controllarr, search queries automatically target console gaming categories:

* **Category `1000` (Console)**:
  * `1010`: Nintendo DS (NDS)
  * `1020`: Sony PlayStation Portable (PSP)
  * `1030`: Nintendo Wii
  * `1040`: Microsoft Xbox
  * `1050`: Microsoft Xbox 360
  * `1060`: Nintendo WiiWare / Virtual Console
  * `1070`: Xbox 360 DLC
  * `1080`: Sony PlayStation 3 (PS3)
  * `1090`: Other Console
  * `1110`: Nintendo 3DS
  * `1120`: Sony PlayStation Vita (PS Vita)
  * `1130`: Nintendo Wii U
  * `1140`: Microsoft Xbox One
  * `1180`: Sony PlayStation 4 (PS4)
* **Category `8000` (Other / Misc)**:
  * `8010`: Misc / Archive Packs / Full-set collections
  * `8020`: Hashed ROM Sets

> [!NOTE]
> Controllarr's Newznab integration automatically selects these categories by default and prevents TV categories (`5000`) from cluttering your indexer options. Even when entering a custom Newznab URL whose `/api?t=caps` endpoint returns empty or non-console categories, Controllarr preserves the default console categories (`1000` / `8000`).
> Additionally, Newznab indexers feature a built-in **"Filter Non-Game Categories"** toggle (enabled by default) that purges any stray TV (`5000`), movie (`2000`), music (`3000`), or book (`7000`) releases that an indexer might cross-return in multi-category searches.

### Game Title Normalization & Scene Release Matching
Controllarr automatically strips complex DAT catalog region and language parentheses (such as `Pokemon Ultra Sun (USA) (En,Ja,Fr,De,Es,It,Zh-Hant,Zh-Hans)` -> `Pokemon Ultra Sun`) before querying Newznab indexers via standard `t=search`. The decision engine normalizes dot and underscore delimiters and strips scene release group tags (`-GROUP`), seamlessly matching scene-standard releases like `Pokemon.Ultra.Sun.USA.3DS-SUXXORS` to your monitored game library.

---

## 4. Interactive Search & Release Format Badges

When performing an Interactive Search for an individual game or platform collection:
* **Format Column**: Replaced the legacy TV "Quality" column with a dedicated **Format** column displaying clean uppercase extension badges (e.g. `3DS`, `CIA`, `CHD`, `ISO`, `SFC`, `NES`, `ZIP`, `7Z`). This provides instant visual clarity on whether a release is a raw ROM, optical disc image, or compressed archive.
* **Platform Compatibility Gate**: Releases are validated through `PlatformCompatibilityValidator`, ensuring cartridge platforms (such as NES, SNES, N64, Game Boy, GBA, Genesis, 3DS, Switch) reject incompatible disc formats (`.iso`, `.chd`, `.rvz`, `.wbfs`) and other consoles' exclusive extensions.
* **Format Sorting & Filtering**: The Interactive Search table allows filtering and sorting directly by release format to help you pick the exact container desired for your emulator or flash-cart.

---

### Automatic Preset Naming
When adding a new indexer from a preset template (such as NZBgeek, DrunkenSlug, or DOGnzb), Controllarr automatically pre-populates the indexer's **Name** field with the selected provider's canonical title, eliminating repetitive manual typing.

---

## 4. Platform Collection Search ("Search for Collection")

In addition to searching for individual missing games, Controllarr provides a dedicated **"Search for Collection"** button on every Platform Details page (located at the top action bar next to "Search Monitored"):
* Triggers a targeted `PlatformCollectionSearchCommand` that queries configured Usenet, Torrent, and Internet Archive indexers specifically for full ROM collections, 1G1R archives, and complete platform sets.
* Dispatches platform-level collection naming conventions (`@{shortName}`, `[{libretroSystemName}`, `{platform} complete`, `{platform} romset`, `{platform} full set`, `1g1r`, `no-intro`, `redump`) across configured categories rather than splitting the search across individual regions.
* Automatically queries Newznab and Usenet indexers with general searches (`t=search`) under console categories (1000+), omitting TV-specific episode and season filters to ensure full package releases are captured.
* Allows rapidly populating new or sparse platform libraries with full verified collections in a single operation.

---

## 5. Torrent Indexers (Torznab)

Controllarr connects to any Torznab indexer, including self-hosted aggregators like **Prowlarr** and **Jackett**.

### Setup
1. **Automatic Sync (Recommended)**: Go to **Settings** → **Indexers** and click **Prowlarr Sync** in the toolbar:
   * Enter your **Prowlarr URL** (e.g. `http://localhost:9696`) and **Prowlarr API Key**.
   * Choose whether to sync **Usenet Indexers (Newznab)**, **Torrent Indexers (Torznab)**, filter to **Only Console/Game Category Indexers**, and **Remove Stale Prowlarr Indexers**.
   * Click **Test & Load Indexers** to preview discovered Prowlarr indexers and their console categories (`1000`–`1180`), then click **Sync Indexers**. Controllarr creates or updates each indexer in place with `FilterNonGameCategories = true`.
2. **Manual Preset**: Alternatively, go to **Settings** → **Indexers** → **+** and select **Prowlarr (Usenet)** (`Newznab`) or **Prowlarr (Torrent)** (`Torznab`), or add any Torznab URL directly:
   * Configure **Minimum Seeders** (defaults to 1) to prevent grabbing stalled or dead torrents.
   * **Reject Blocklisted Hashes**: Automatically blocks known bad torrent info-hashes.

---

## 6. Interactive Search Format Badging & TV/Video Release Filtering

### Interactive Search "Format" Column
Controllarr eliminates the legacy TV "Quality" column in Interactive Search and replaces it with a clean **Format** column displaying uppercase extension badges (e.g., `.ZIP`, `.7Z`, `.CHD`, `.ISO`, `.SFC`, `.NES`, `.3DS`, `.CIA`):
* Directly surfaces the packaging and disc/ROM structure of releases to help identify the exact dump type.
* Supports sorting and filtering by file format across Interactive Search results.

### Automated TV and Video Release Elimination
To prevent non-game TV episodes and movie releases from bleeding into game search results:
* **Strict Non-Game Filter (`FilterNonGameCategories`)**: Indexers automatically discard video and TV categories (`5000-5999`, `2000-2999`).
* **Title Regex Validation (`PlatformCompatibilityValidator.IsTvOrVideoRelease`)**: Incoming reports with TV episode tags (`S01E01`, `1x01`), video codec identifiers (`HDTV`, `XviD`, `x264`, `x265`, `WEB-DL`), or anime release group tags are automatically filtered out during RSS syncs and rejected by the Download Decision Engine.
