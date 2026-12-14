# Supported Platforms & Regional Model

Controllarr organizes video game console, handheld, and hardware add-on libraries using a standardized **HTGDB 10-Region Model**, canonical No-Intro/Redump/TOSEC/Libretro DAT/MAME Software List/SMDB/NSWDB catalogs, and automatic **Regional Console Aliases**.

---

## Regional Console Aliases

Gaming hardware was frequently marketed under different names across North America, Europe, and Japan. Controllarr natively recognizes regional console aliases in search queries, catalog population, indexer matching, region headers, and Virtual Libraries:

| Primary Canonical Platform | Territory | Regional Console Alias |
|---|---|---|
| **Nintendo Entertainment System (NES)** | Japan | **Famicom** (Family Computer) |
| **Super Nintendo Entertainment System (SNES)** | Japan | **Super Famicom** |
| **Sega Genesis** | Europe / Japan | **Mega Drive** |
| **Sega CD** | Europe / Japan | **Mega CD** |
| **TurboGrafx-16** | Japan | **PC Engine** |
| **TurboGrafx-CD** | Japan | **PC Engine CD-ROM²** |

### How Controllarr Uses Regional Aliases
1. **Indexer Parsing & Matching**: When indexers list releases under `Mega Drive`, `Famicom`, `Super Famicom`, or `PC Engine`, Controllarr automatically maps them to the matching platform and region.
2. **Platform Details Region Headers**: Viewing the **Japan** section of NES automatically displays `Japan (Famicom)`, and viewing **Europe** or **Japan** on Sega Genesis displays `Mega Drive`.
3. **Database Search & UI**: Searching for "Famicom", "Super Famicom", "Mega Drive", or "PC Engine" in **Add New Platform or Game** resolves directly to the matching platform.

---

## The HTGDB 10-Region Model & Custom Ordering

Each platform's catalog is partitioned into ten HTGDB-aligned regional and content sections (plus **BIOS**). You can customize the display and 1G1R priority order of these sections at any time via drag-and-drop in **Settings** → **Collection Settings** → **Platform Region & Section Ordering**:

| Default Order | Region # | Section Name | Description | Verification / Source |
|---|---|---|---|---|
| **1** | `1` | **US** | Commercial retail releases for North America (NTSC-U), `(World)` sets, and US-inclusive multi-region titles | HTGDB/SMDB first, falling back to No-Intro / Redump / NSWDB |
| **2** | `2` | **EUR** | Commercial retail releases for European / PAL territories | HTGDB/SMDB first, falling back to No-Intro / Redump / NSWDB |
| **3** | `3` | **JPN** | Commercial retail releases for Japan (NTSC-J) | HTGDB/SMDB first, falling back to No-Intro / Redump / NSWDB |
| **4** | `4` | **Other Regions** | Exclusive non-US/EUR/JPN territories (`Australia`, `Brazil`, `Canada`, `Korea`, `China`, `Taiwan`, `Asia`, etc.) and strict fallback when no verification DB specifies a region | HTGDB/SMDB / No-Intro / Redump / NSWDB / TOSEC |
| **5** | `0` | **Unlicensed** | Era-authentic unlicensed releases (`(Unl)`, `(Pirate)`, Tengen, Camerica, Wisdom Tree, Color Dreams, Sachen, AVE) | HTGDB/SMDB / No-Intro / TOSEC |
| **6** | `5` | **Aftermarket & Homebrew** | Modern homebrew games, indie cartridges, and aftermarket releases (preserving distinct `Aftermarket` / `Homebrew` badges) | Hash-gated against HTGDB/SMDB / No-Intro / TOSEC |
| **7** | `9` | **Translations** | Fan translation patches and community localization builds | Hash-gated against HTGDB/SMDB / TOSEC |
| **8** | `6` | **ROM Hacks** | Quality-of-life ROM hacks and community overhauls | Hash-gated against HTGDB/SMDB / TOSEC |
| **9** | `7` | **Utilities** | Test, aging, diagnostic, sound-test, and calibration cartridges/discs | HTGDB/SMDB / No-Intro / Redump / TOSEC |
| **10** | `8` | **Books, Magazines, and Samplers** | Electronic periodicals, comics, reference titles, and sampler discs (`Interactive CD Sampler`, `PlayStation Underground`, `Famitsu Wave`), grouped under one primary title with individual releases folded as **`Issue ...`** versions | HTGDB/SMDB / Redump / TOSEC |

*(Notes: Regions are assigned strictly from authoritative DAT/DB metadata — **zero heuristic guessing** — with HTGDB/SMDB taking precedence and cross-DB fallback to the next verification database when needed, defaulting unregionalized entries strictly to **Other Regions**. Pre-release **Betas, Prototypes, Demos, Samples, and Revisions** are folded as versions under their parent retail game inside its geographic region and are never considered for 1G1R. Virtual Console releases are split into dedicated add-on platforms (`Wii Virtual Console`, `Wii U Virtual Console`, `3DS Virtual Console`), and fantasy/indie consoles (`PICO-8`, `Uzebox`, `TIC-80`, `WASM-4`, `Arduboy`) are also supported.)*

---

## Supported Console Matrix

### 1. Nintendo

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **Nintendo Entertainment System (NES)** | **Famicom** | `nes` | Cartridge | `.nes`, `.unf`, `.fds` | `.zip` |
| **Famicom Disk System (FDS)** | — | `fds` | Magnetic Disk | `.fds` | `.zip` |
| **Super Nintendo Entertainment System (SNES)** | **Super Famicom** | `snes` | Cartridge | `.sfc`, `.smc` | `.zip` |
| **Nintendo 64 (N64)** | — | `n64` | Cartridge | `.z64`, `.n64`, `.v64` | `.zip` |
| **Nintendo GameCube** | — | `gamecube`| Optical Disc | `.iso`, `.rvz`, `.ciso`, `.gcm` | `.rvz` (via `dolphin-tool`) |
| **Nintendo Wii** | — | `wii` | Optical Disc | `.iso`, `.rvz`, `.wbfs` | `.rvz` (via `dolphin-tool`) |
| **Nintendo Wii U** | — | `wiiu` | Optical Disc | `.wux`, `.wud`, `.rpx` | `.wux` / Raw |
| **Nintendo Switch** | — | `switch` | Cartridge/Flash | `.xci`, `.nsp` | Raw / Compressed |

---

### 2. Nintendo Handhelds

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **Game Boy** | — | `gb` | Cartridge | `.gb` | `.zip` |
| **Game Boy Color** | — | `gbc` | Cartridge | `.gbc` | `.zip` |
| **Game Boy Advance** | — | `gba` | Cartridge | `.gba` | `.zip` |
| **Nintendo DS** | — | `nds` | Flash Card | `.nds` | `.zip` |
| **Nintendo 3DS** | — | `3ds` | Flash Card | `.3ds`, `.cia` | Raw |
| **Virtual Boy** | — | `vb` | Cartridge | `.vb` | `.zip` |

---

### 3. Sega

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **SG-1000** | — | `sg1000` | Cartridge | `.sg` | `.zip` |
| **Sega Master System** | — | `sms` | Cartridge | `.sms` | `.zip` |
| **Sega Genesis** | **Mega Drive** | `genesis` | Cartridge | `.md`, `.smd`, `.bin`, `.gen` | `.zip` |
| **Sega CD** | **Mega CD** | `segacd` | Optical Disc | `.chd`, `.cue`, `.bin`, `.iso` | `.chd` (via `chdman`) |
| **Sega 32X** | — | `sega32x` | Cartridge | `.32x`, `.bin` | `.zip` |
| **Sega Saturn** | — | `saturn` | Optical Disc | `.chd`, `.cue`, `.bin`, `.iso` | `.chd` (via `chdman`) |
| **Sega Dreamcast** | — | `dreamcast`| Optical Disc | `.chd`, `.cdi`, `.gdi`, `.cue` | `.chd` (via `chdman`) |
| **Sega Game Gear** | — | `gamegear` | Cartridge | `.gg` | `.zip` |

---

### 4. Sony

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **PlayStation (PS1)** | — | `ps1` | Optical Disc | `.chd`, `.cue`, `.bin`, `.pbp`, `.iso` | `.chd` (via `chdman`) |
| **PlayStation 2 (PS2)** | — | `ps2` | Optical Disc | `.chd`, `.iso`, `.cso` | `.chd` (via `chdman`) |
| **PlayStation 3 (PS3)** | — | `ps3` | Blu-ray Disc | `.iso`, Folder structure (`PS3_GAME`) | `.iso` |
| **PlayStation Portable (PSP)**| — | `psp` | UMD Disc | `.iso`, `.cso`, `.chd` | `.chd` / `.cso` |
| **PlayStation Vita** | — | `psvita` | Cartridge/Flash | `.vpk`, `.zip`, NoNpDrm folders | Raw |

---

### 5. Microsoft

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **Microsoft Xbox (Original)** | — | `xbox` | Optical Disc | `.iso`, `.xbe`, Folder structure | `.iso` (XISO) |
| **Microsoft Xbox 360** | — | `xbox360` | Optical Disc | `.iso`, `.xex`, GOD format | Raw / `.iso` |

---

### 6. NEC & SNK

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **TurboGrafx-16** | **PC Engine** | `pce` | HuCard | `.pce` | `.zip` |
| **TurboGrafx-CD** | **PC Engine CD-ROM²** | `pcecd` | Optical Disc | `.chd`, `.cue`, `.bin` | `.chd` (via `chdman`) |
| **PC-FX** | — | `pcfx` | Optical Disc | `.chd`, `.cue`, `.bin` | `.chd` (via `chdman`) |
| **Neo Geo AES / MVS** | — | `neogeo` | Cartridge | `.zip`, `.7z`, `.neo` | `.zip` |
| **Neo Geo CD** | — | `neogeocd` | Optical Disc | `.chd`, `.cue`, `.bin` | `.chd` (via `chdman`) |
| **Neo Geo Pocket / Color** | — | `ngp` | Cartridge | `.ngp`, `.ngc` | `.zip` |

---

### 7. Classic & Specialty Systems

| Platform | Regional Alias (JP/EU) | Short Code | Media Type | Supported Extensions | Auto-Compression (`Enable Compression`) |
|---|---|---|---|---|---|
| **Atari 2600** | — | `atari2600`| Cartridge | `.a26`, `.bin` | `.zip` |
| **Atari 5200** | — | `atari5200`| Cartridge | `.a52`, `.bin` | `.zip` |
| **Atari 7800** | — | `atari7800`| Cartridge | `.a78`, `.bin` | `.zip` |
| **Atari Lynx** | — | `lynx` | Cartridge | `.lnx` | `.zip` |
| **Atari Jaguar / Jaguar CD** | — | `jaguar` | Cartridge/CD | `.j64`, `.jag`, `.chd` | `.zip` / `.chd` |
| **3DO Interactive Multiplayer**| — | `3do` | Optical Disc | `.chd`, `.iso`, `.cue` | `.chd` (via `chdman`) |
| **Philips CD-i** | — | `cdi` | Optical Disc | `.chd`, `.iso`, `.cue` | `.chd` (via `chdman`) |
| **Bandai WonderSwan / Color** | — | `wonderswan`| Cartridge | `.ws`, `.wsc` | `.zip` |
| **ColecoVision** | — | `colecovision`| Cartridge | `.col`, `.bin` | `.zip` |
| **Mattel Intellivision** | — | `intellivision`| Cartridge | `.int`, `.bin` | `.zip` |
| **Vectrex** | — | `vectrex` | Cartridge | `.vec`, `.bin` | `.zip` |
