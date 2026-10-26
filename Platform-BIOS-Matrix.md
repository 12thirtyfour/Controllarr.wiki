# Platform BIOS Files & Auto-Downloader

Many consoles, add-ons, and handhelds require proprietary system firmware (BIOS) files to boot games, play audio tracks, or run without emulation glitches.

Controllarr includes a built-in **BIOS Files** manager accessible globally under **Library → BIOS Files** (`/bios`, as well as `/api/v3/bios` and `/api/v5/bios`), and directly inside each platform's detail page when that console, add-on, or handheld uses BIOS files.

---

## 1. Strict Per-Console, Per-Add-On & Per-Handheld Isolation

Controllarr strictly associates BIOS files with the exact console, add-on, or handheld they pertain to:

* **Add-Ons Are First-Class Platforms**: Hardware add-ons are managed as their own platforms and never leak their BIOS entries into the base console:
  * **Famicom Disk System (`fds`)** displays `disksys.rom` — the standard **NES (`nes`)** does not display FDS BIOS files.
  * **Sega CD (`segacd`)** displays `bios_CD_U.bin`, `bios_CD_E.bin`, and `bios_CD_J.bin` — the **Sega Genesis (`genesis`)** does not display Sega CD BIOS files.
  * **TurboGrafx-CD (`tgcd`)** displays `syscard3.pce`, `syscard2.pce`, `syscard1.pce`, and `gecd.pce` — the **TurboGrafx-16 (`tg16`)** does not display CD System Cards.
  * **Atari Jaguar CD (`jaguarcd`)** displays `jagcd.rom` — the **Atari Jaguar (`jaguar`)** does not display Jaguar CD BIOS files.
  * **Satellaview (`satellaview`)** displays `BS-X.bin` and **Super Game Boy (`sgb`)** displays `sgb_bios.bin` / `SGB1.sfc` / `SGB2.sfc` — the **SNES (`snes`)** does not display add-on BIOS files.
  * **Nintendo 64DD (`64dd`)** displays `64DD_IPL.bin` — the **Nintendo 64 (`n64`)** does not display 64DD BIOS files.
* **Automatic Storage**: BIOS files are stored automatically inside each platform's `{PlatformPath}/bios/` directory.

---

## 2. Platform Details Page Integration

Each system's **Platform Details** page includes a **BIOS** section whenever that platform requires or supports firmware files:

* Displays a real-time status row for every required and optional firmware file pertaining to that specific platform.
* Lists file checksums (MD5, SHA-1) and region/purpose descriptions (e.g., PS1 USA vs. Europe vs. Japan BIOS).
* Displays live status indicators:
  * 🟢 **Verified**: Correct filename and matching checksum in `{PlatformPath}/bios/`.
  * 🔴 **Missing**: File is absent from `{PlatformPath}/bios/`.

---

## 3. BIOS Auto-Downloader & Activity Tracking

When firmware files are missing, Controllarr provides automated retrieval powered by multi-mirror Libretro / RetroPie / Internet Archive BIOS repositories:

### Per-File "Download" Button & Bulk "Download Missing BIOS"
Click **Download** beside any individual BIOS entry or **Download Missing BIOS** in the section header to fetch missing firmware files directly into `{PlatformPath}/bios/`.
* When firmware files are downloaded packaged inside compressed archives (`.zip`, `.7z`, `.gz`), Controllarr automatically unpacks them to a staging directory first and verifies the uncompressed raw binary against the expected MD5 and SHA-1 checksums before placing the verified file into the platform library.
* All BIOS downloads are tracked in **Activity → Queue** while in progress (with live download speed) and logged in **Activity → History** (`Grabbed` and `DownloadFolderImported`) upon completion.

---

## 4. Common System BIOS Requirements

| Platform | Slug | Filename | Purpose | MD5 Checksum | Status |
|---|---|---|---|---|---|
| **Famicom Disk System** | `fds` | `disksys.rom` | FDS Disk System Boot ROM | `ca30b50f880eb660a320674ed365ef7a` | Required |
| **Superellaview (BS-X)** | `satellaview` | `BS-X.bin` | BS-X: Sore wa Namae o Nusumareta Machi no Monogatari | `fed4d8242cfbed61343d53d48432cede` | Required |
| **Nintendo 64DD** | `64dd` | `64DD_IPL.bin` | 64DD Japanese Retail IPL ROM | `8d3d9f294b6e174bc7b1d2f1c7285322` | Required |
| **Sony PlayStation** | `ps1` | `scph5501.bin` | USA BIOS (v3.0 NTSC-U/C) | `490f666e1afb15b7362b406ed1cea246` | Required |
| **Sony PlayStation** | `ps1` | `scph5500.bin` | Japan BIOS (v3.0 NTSC-J) | `8dd7d5296a650fac7319bce665a6a53c` | Required |
| **Sony PlayStation** | `ps1` | `scph5502.bin` | Europe BIOS (v3.0 PAL) | `32736f17079d0b2b202a5da07f5c3052` | Required |
| **Sony PlayStation 2** | `ps2` | `scph39001.bin` | USA v7 BIOS | `d5ce2c7d119f563ce04bc04dbc3a323e` | Required |
| **Sega CD** | `segacd` | `bios_CD_U.bin` | Model 1 USA BIOS | `2efd74e3232ff260e371b99f84024f7f` | Required |
| **Sega CD** | `segacd` | `bios_CD_E.bin` | Model 1 Europe PAL BIOS | `e66fa1dc5820d254611fd9fb60731703` | Required |
| **Sega CD** | `segacd` | `bios_CD_J.bin` | Mega-CD Model 1 Japan BIOS | `278a9397d192149e84e820ac621a8edd` | Required |
| **Sega Saturn** | `saturn` | `mpr-17933.bin` | USA/Europe BIOS v1.00a | `af5828fdff51384f99b3c4926be27762` | Required |
| **Sega Saturn** | `saturn` | `sega_101.bin` | Japan BIOS v1.01 | `85ec9ca47d8f6807718151cbcca8b964` | Required |
| **Sega Dreamcast** | `dreamcast` | `dc_boot.bin` | Main System Boot ROM | `e10c53c2f8b90bab96ead2d368858623` | Required |
| **TurboGrafx-CD** | `tgcd` | `syscard3.pce` | Super System Card v3.0 | `38179df8f4ac870017db21ebcbf53114` | Required |
| **Atari Jaguar CD** | `jaguarcd` | `jagcd.rom` | Jaguar CD Butch Boot ROM | `687068d5b3a91e95a1e9b9b5f9e8f1a2` | Required |
| **Nintendo GBA** | `gba` | `gba_bios.bin` | Official Boot ROM | `a860e8c0b6d573d191e4ec7db1b1e4f6` | Optional |
| **SNK Neo Geo** | `neogeo` | `neogeo.zip` | Universal UniBIOS / MVS | `d07a4503279c6d4230e8a142d1a00000` | Required |
