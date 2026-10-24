# In-Browser Play, Libretro & Emulation Settings, and RetroAchievements

Controllarr allows you to enjoy your game library immediately from the web browser using WebAssembly Libretro cores (`EmulatorJS`) or launch games directly into local Desktop **RetroArch** installations.

---

## 1. Libretro & Emulation Settings (`Settings -> Libretro & Emulation`)

Navigate to **Settings -> Libretro & Emulation** (`/settings/libretro`) to configure all emulation behaviors, local RetroArch paths, shaders, and per-platform Libretro cores:

* **Emulation & Game Launch Behavior**:
  * **Enable In-Browser Libretro Web Player**: Toggle the built-in WebAssembly (`EmulatorJS`) player at `/webplayer`.
  * **Preferred Game Launch Mode**:
    * `In-Browser Libretro Web Player (WebAssembly / EmulatorJS)`
    * `Local RetroArch Desktop Process`
    * `Desktop URI Protocol Handler (controllarr://play)`
  * **Default CRT / LCD Shader Filter**: Choose between `None (Crisp Raw Pixels)`, `CRT-Mattias`, `CRT-EasyMode`, `CRT-Aperture`, `CRT-Geom`, `LCD-Grid v2 (Handheld Dot Matrix)`, `2xScaleHQ`, and `SABR v3.0`.
  * **Auto-Inject Verified Platform BIOS**: Automatically mounts verified firmware from the platform's `/bios` folder (`PS1`, `Sega CD`, `Saturn`, `GBA`, `FDS`).
  * **Persist Battery Saves (`.srm` / `.sav`) & Save States**: Preserve battery-backed SRAM saves and save states across sessions.
  * **Pass RetroAchievements Session to Player**: Forward your configured RetroAchievements credentials when launching supported Libretro cores.
  * **Start Emulator in Fullscreen**: Launch games in fullscreen (`-f` for desktop RetroArch).
* **Desktop RetroArch Integration**:
  * Configure your local **RetroArch Executable Path**, **Libretro Cores Directory** (`*_libretro.dll` / `.dylib` / `.so`), and optional **Custom `retroarch.cfg` Path**.
* **WebAssembly Core Asset Delivery**:
  * Configure the **Libretro WebAssembly Data URL** (defaults to `https://cdn.emulatorjs.org/stable/data/`, or point to a self-hosted static asset directory).
* **Per-Platform Libretro Core Assignments**:
  * Select your preferred Libretro core per console/handheld (e.g., `nestopia` / `fceumm` / `mesen` for NES, `snes9x` / `bsnes` for SNES, `sameboy` / `gambatte` / `mgba` for GB/GBC, `mgba` / `vba_next` for GBA, `genesis_plus_gx` / `picodrive` for Genesis/Master System/Sega CD, `mednafen_psx_hw` / `pcsx_rearmed` / `swanstation` for PS1, `mupen64plus_next` / `parallel_n64` for N64, `melonds` / `desmume` for DS, `ppsspp` for PSP, `fbneo` / `mame2003_plus` for Neo Geo/Arcade, `pcsx2` for PS2, and `dolphin` for GameCube/Wii).

---

## 2. Instant In-Browser Play (`/webplayer`)

* Click the **Play Game (Libretro)** button (`▶`) on any game row that has a downloaded ROM in your platform library table, or click **Play Now** in the platform toolbar.
* Controllarr opens `/webplayer?gameId={gameId}`, streams the verified ROM binary from `GET /api/v3/gamelauncher/{gameId}/rom`, and boots the assigned WebAssembly Libretro core.
* From the Web Player header bar, you can:
  * Switch CRT/LCD shaders on the fly.
  * Click **Launch Desktop RetroArch** (`POST /api/v3/gamelauncher/{gameId}/launch`) to open the ROM in your local native RetroArch installation.
  * Trigger the **`controllarr://` URI** handler.

---

## 3. Desktop Launcher Protocol (`controllarr://`)

For resource-intensive or 6th-generation optical disc systems (`PlayStation 2`, `GameCube`, `Wii`):
* Clicking **Launch Desktop RetroArch** or **controllarr:// URI** invokes native desktop execution:
  ```text
  controllarr://play/{gameId}?core={core}&rom={romPath}
  ```

---

## 4. RetroAchievements Integration (`Settings -> RetroAchievements`)

Controllarr features direct integration with **[RetroAchievements.org](https://retroachievements.org/)**.

### Setting Up Your Account
1. Create a free account at [RetroAchievements.org](https://retroachievements.org/).
2. In Controllarr, navigate to **Settings -> RetroAchievements** (`/settings/retroachievements`).
3. Enter your **Username** and your **Web API Key** (found in your RetroAchievements control panel under "Keys").
4. Click **Test & Save**: Controllarr validates your credentials and syncs your library mastery progress.
