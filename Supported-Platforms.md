# Supported Platforms & Regional Model

Controllarr organizes video game console, handheld, and hardware add-on libraries using a standardized **8-Region Model**, canonical No-Intro/Redump/TOSEC DAT catalogs, and automatic **Regional Console Aliases**.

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

## The 8-Region Model & Custom Ordering

Each platform's catalog is partitioned into eight distinct regional and content sections. You can customize the display and 1G1R priority order of these sections at any time via drag-and-drop in **Settings** → **Media Management** → **Platform Region & Section Ordering**:

| Default Order | Section Name | Description | Default Monitored | Verification / Source |
|---|---|---|---|---|
| **1** | **USA** | Commercial retail releases for North America (NTSC-U) | Enabled (`true`) | Unified No-Intro / Redump DATs |
| **2** | **Europe** | Commercial retail releases for European / PAL territories | Enabled (`true`) | Unified No-Intro / Redump DATs |
| **3** | **Japan** | Commercial retail releases for Japan (NTSC-J) | Enabled (`true`) | Unified No-Intro / Redump DATs |
| **4** | **World / International** | Global releases and multi-region dumps | Enabled (`true`) | Unified No-Intro / Redump DATs |
| **5** | **Other Regions** | Official releases from Asia, Korea, China, Taiwan, Brazil, Australia, Canada, Latin America, Spain, France, Germany, Italy, etc. | Disabled (`false`) | Unified No-Intro / Redump DATs |
| **6** | **Unlicensed** | Era-authentic unlicensed releases (`(Unl)`, `(Pirate)`, Tengen, Camerica, Wisdom Tree, Color Dreams, Sachen, AVE) | Disabled (`false`) | No-Intro / TOSEC DATs |
| **7** | **Aftermarket & Homebrew** | Modern homebrew games, indie cartridges, and aftermarket releases | Disabled (`false`) | Hash-gated against HTGDB / SMDB / No-Intro |
| **8** | **Hacks & Translations** | Fan translation patches, quality-of-life ROM hacks, and community overhauls | Disabled (`false`) | Hash-gated against HTGDB / SMDB databases |

*(Note: Pre-release **Prototypes, Betas, and Demos** are grouped as versions of their parent game rather than a separate region section, and are never considered for 1G1R).*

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
