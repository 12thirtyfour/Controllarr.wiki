# Installation Guide

> [!WARNING]
> **Release Candidate (`v1.0.0-rc.4.5`) — Do Not Use on an Established Library**  
> Controllarr is currently in **Release Candidate (`v1.0.0-rc.4.5`)**. Do **not** trust pre-release builds with an already established ROM or game library. Always test using a **separate copy** of your library to prevent any potential file loss until a final stable build (`v1.0.0+`) is released and verified across a broader user base.

Controllarr is distributed as a self-contained cross-platform application powered by the .NET 10 runtime and a modern React/Vite single-page application.

---

## System Requirements

* **Operating System**:
  * **macOS**: macOS 12 (Monterey) or higher (Native Apple Silicon `arm64` and Intel `x64`).
  * **Linux**: glibc 2.27+ (`linux-x64`, `linux-arm64`, `linux-arm`) or musl-based (`linux-musl-x64`, `linux-musl-arm64`).
  * **Windows**: Windows 10 (version 1809+) or Windows 11; Windows Server 2019+.
  * **FreeBSD**: FreeBSD 13+.
* **Memory**: 512 MB minimum, 2 GB+ recommended for scanning multi-gigabyte disc archives.
* **Storage**: 250 MB for the Controllarr application binary, plus your ROM and disc image storage.
* **Network**: Default application port **`7050`** (configurable in `config.xml`).

---

## 1. Docker & Docker Compose (`linux/amd64` & `linux/arm64`)

Controllarr includes a production-ready multi-architecture `Dockerfile` and `docker-compose.yml` that bundles the `.NET 10` backend, the compiled React/Vite frontend UI (`/app/bin/UI`), `chdman` (`mame-tools`), `dolphin-tool`, `7z` (`p7zip-full`), `sqlite3`, non-root `PUID`/`PGID` execution (`gosu`), and automatic `/app/package_info` (`UpdateMethod=Docker`) registration.

### Option A: `docker-compose.yml` (Recommended)
Create a `docker-compose.yml` file (or use the one in the repository root):
```yaml
services:
  controllarr:
    image: ghcr.io/12thirtyfour/controllarr:latest
    container_name: controllarr
    environment:
      - PUID=1000
      - PGID=1000
      - UMASK=002
      - TZ=UTC
    ports:
      - "7050:7050"
    volumes:
      - ./config:/config
      - ./roms:/roms
      - ./downloads:/downloads
    restart: unless-stopped
```

Start the container:
```bash
docker compose up -d
```

### Option B: Multi-Architecture Build (`docker buildx`)
```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg BRANCH=develop \
  --build-arg VERSION=5.0.0.160 \
  -t ghcr.io/12thirtyfour/controllarr:latest .
```

### Option C: TrueNAS SCALE (Community App Compliant YAML with iX Volume)
On TrueNAS SCALE (24.10+ Electric Eel or newer), you can deploy Controllarr as a **Custom App** via YAML with full non-root security hardening. The Controllarr container image pre-creates UID/GID `568:568` (`controllarr`) and pre-owns `/config`, `/roms`, and `/downloads`, so direct non-root deployments start immediately without requiring root or `gosu`:

```yaml
services:
  controllarr:
    image: ghcr.io/12thirtyfour/controllarr:latest
    container_name: controllarr
    user: "568:568"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp
    restart: unless-stopped
    environment:
      - TZ=UTC
      - UMASK=002
      - CONTROLLARR__SERVER__PORT=7050
    ports:
      - "7050:7050"
    volumes:
      # Primary app data (DB, DAT cache, settings, BIOS, logs) in an iX Volume
      - controllarr_config:/config
      # Update these host paths to match your TrueNAS ZFS datasets
      - /mnt/YOUR_POOL/roms:/roms
      - /mnt/YOUR_POOL/downloads:/downloads

volumes:
  controllarr_config:
```

**TrueNAS Deployment Notes:**
* **Non-Root Security Hardening**: Running directly as `user: "568:568"` with `cap_drop: [ALL]`, `no-new-privileges:true`, `read_only: true`, and `tmpfs: [/tmp]` complies with TrueNAS Community App security guidelines and skips root privilege-drop (`gosu`) overhead at startup. If you instead run the container as root with a custom `PUID`/`PGID` (e.g., `1000:1000`), keep `CAP_SETUID`/`CAP_SETGID` available so `gosu` can drop privileges cleanly.
* **iX Volume & Declared Volumes**: Defining `controllarr_config` under top-level `volumes:` instructs TrueNAS SCALE to automatically provision and manage it as an **iX Volume** inside your `ix-apps` dataset. Only `/config` is declared as a `VOLUME` in the image to avoid orphaned anonymous volumes for custom mounts.
* **`CONTROLLARR__SERVER__PORT`**: Overrides the internal listening port if needed (default `7050`); the container `HEALTHCHECK` automatically honors this variable.
* **Dataset Paths**: Replace `/mnt/YOUR_POOL/roms` and `/mnt/YOUR_POOL/downloads` with your actual TrueNAS ZFS dataset paths before deploying (ensure UID/GID `568` has read/write access on those datasets).
* **Web UI**: Once deployed, access Controllarr at `http://<TRUENAS_IP>:7050`.

### Container Environment Variables & Volumes
| Variable / Volume | Default | Description |
|---|---|---|
| `PUID` / `USER_ID` | `568` (`1000` in standard compose) | User ID under which `/app/bin/Controllarr` runs inside the container (when started as root for `gosu` step-down; ignored if `user:` is already non-root) |
| `PGID` / `GROUP_ID` | `568` (`1000` in standard compose) | Group ID under which `/app/bin/Controllarr` runs inside the container |
| `UMASK` / `UMASK_SET` | `002` | File creation umask for imported ROMs, media assets, and `gamelist.xml` |
| `CONTROLLARR__SERVER__PORT` | `7050` | HTTP server listening port (also respected by Docker `HEALTHCHECK`) |
| `TZ` | `UTC` | Container timezone (e.g., `America/Chicago`, `Europe/London`) |
| `/config` | `VOLUME` | Persistent AppData directory (`controllarr.db`, `config.xml`, `logs/`, `MediaCover/`) |
| `/roms` | Mount | Root folder for curated console platform libraries |
| `/downloads` | Mount | Staging folder shared with Usenet/BitTorrent download clients |

---

## 2. Installation on macOS

Controllarr provides native packages for both Apple Silicon (M1/M2/M3/M4) and Intel Macs:

### Option A: Binary Archive
1. Download the latest `Controllarr.osx-arm64.tar.gz` (or `Controllarr.osx-x64.tar.gz` for Intel) from the [Releases](https://github.com/12thirtyfour/Controllarr/releases) page.
2. Extract the archive into your preferred application location:
   ```bash
   tar -xvf Controllarr.osx-arm64.tar.gz -C /Applications/
   cd /Applications/Controllarr
   ```
3. Run Controllarr:
   ```bash
   ./Controllarr --nobrowser
   ```
4. Access the web interface at **`http://localhost:7050`**.

### Option B: Building from Source
```bash
# 1. Install prerequisites (Node.js, Yarn, and .NET 10 SDK)
brew install dotnet-sdk node yarn

# 2. Clone repository
git clone https://github.com/12thirtyfour/Controllarr.git
cd Controllarr

# 3. Build React frontend
yarn install
yarn build

# 4. Build .NET backend
dotnet build src/Controllarr.sln --configuration Release

# 5. Launch
./_output/net10.0/Controllarr --nobrowser
```

---

## 3. Installation & Building from Source on Linux

Controllarr runs natively on any modern Linux distribution with glibc 2.27+ (`x86_64`, `aarch64`, `armhf`) or musl libc (`Alpine Linux`).

### System Prerequisites

#### 1. .NET 10.0 SDK
Controllarr requires the .NET 10.0 SDK to compile and run the backend from source:
* **Ubuntu / Debian**:
  ```bash
  sudo apt-get update && sudo apt-get install -y curl libicu-dev
  curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel 10.0 --install-dir /usr/share/dotnet
  sudo ln -sf /usr/share/dotnet/dotnet /usr/bin/dotnet
  ```
* **Fedora / RHEL**:
  ```bash
  sudo dnf install -y dotnet-sdk-10.0
  ```
* **Arch Linux / Manjaro**:
  ```bash
  sudo pacman -S --needed dotnet-sdk-10.0
  ```

#### 2. Node.js (v20+ / v24+) & Yarn
Required to compile the React 19 / TypeScript single-page frontend UI:
* **Ubuntu / Debian**:
  ```bash
  curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
  sudo apt-get install -y nodejs
  sudo corepack enable
  corepack prepare yarn@stable --activate
  ```
* **Fedora**:
  ```bash
  sudo dnf install -y nodejs
  sudo corepack enable
  corepack prepare yarn@stable --activate
  ```
* **Arch Linux**:
  ```bash
  sudo pacman -S --needed nodejs npm yarn
  ```

#### 3. Recommended Auxiliary Tools (Compression & Extraction)
To enable automatic disc conversion (`.cue`/`.bin` -> `.chd`, `.iso` -> `.rvz`) and `.7z`/`.rar` archive extraction:
* **Ubuntu / Debian**: `sudo apt-get install -y mame-tools p7zip-full sqlite3`
* **Fedora**: `sudo dnf install -y mame-tools p7zip p7zip-plugins sqlite`
* **Arch Linux**: `sudo pacman -S --needed mame-tools p7zip sqlite`

---

### Option A: Building from Source (Step-by-Step)

```bash
# 1. Clone the repository
git clone https://github.com/12thirtyfour/Controllarr.git
cd Controllarr

# Switch to develop branch (latest active staging/development code)
git checkout develop

# 2. Build the React frontend SPA
corepack enable
yarn --cwd frontend install
yarn --cwd frontend build

# 3. Build the .NET backend solution (Release configuration)
dotnet build src/Controllarr.sln --configuration Release

# 4. Publish deployment package to /opt/Controllarr
sudo mkdir -p /opt/Controllarr
sudo dotnet publish src/NzbDrone.Console/Controllarr.Console.csproj \
  --configuration Release \
  --output /opt/Controllarr \
  --no-self-contained

# Copy the compiled frontend UI distribution into the published application directory
sudo cp -r _output/UI /opt/Controllarr/UI
```

---

### Option B: Pre-Compiled Binary Release

1. Download the latest release tarball from [Releases](https://github.com/12thirtyfour/Controllarr/releases) (e.g., `Controllarr.linux-x64.tar.gz` or `Controllarr.linux-arm64.tar.gz`).
2. Extract directly to `/opt/Controllarr`:
   ```bash
   sudo mkdir -p /opt/Controllarr
   sudo tar -xvf Controllarr.linux-x64.tar.gz -C /opt/Controllarr/
   ```

---

### Step-by-Step: Creating a Dedicated Service User & Setting Permissions

For security, **never run Controllarr as `root`**. Create a dedicated, unprivileged system account (`controllarr`) with its own home/AppData directory:

#### 1. Create the `controllarr` System User and Group
```bash
# Create dedicated system user and group with nologin shell and home at /var/lib/controllarr
sudo useradd -r -s /usr/sbin/nologin -d /var/lib/controllarr -m -U controllarr
```

#### 2. Configure Shared Storage Permissions (Optional)
If your ROM libraries or download staging folders are shared with other media applications or download clients (such as SABnzbd, qBittorrent, or Transmission), add the `controllarr` user to your shared storage group (e.g., `media`):
```bash
sudo usermod -a -G media controllarr
```

#### 3. Set Directory Ownership & Permissions
Separate application binaries (owned by `root` so they cannot be modified by the service) from AppData state and game libraries:
```bash
# Application binaries: owned by root, readable/executable by all
sudo chown -R root:root /opt/Controllarr
sudo chmod -R 755 /opt/Controllarr

# AppData / database directory: owned exclusively by controllarr:controllarr
sudo mkdir -p /var/lib/controllarr
sudo chown -R controllarr:controllarr /var/lib/controllarr
sudo chmod 750 /var/lib/controllarr

# Ensure game library and download staging paths are readable and writable
# (Adjust paths to match your actual library and download mount points)
sudo chown -R controllarr:controllarr /data/roms /data/downloads
sudo chmod -R 775 /data/roms /data/downloads
```

---

### Configuring & Running as a Systemd Service

Create a systemd unit file to manage Controllarr as a persistent background daemon:

1. Create `/etc/systemd/system/controllarr.service`:
   ```bash
   sudo nano /etc/systemd/system/controllarr.service
   ```
2. Paste the following configuration:
   ```ini
   [Unit]
   Description=Controllarr ROM Library Manager
   After=network.target

   [Service]
   Type=simple
   User=controllarr
   Group=controllarr
   UMask=0002
   WorkingDirectory=/opt/Controllarr
   ExecStart=/opt/Controllarr/Controllarr -nobrowser -data=/var/lib/controllarr/
   Restart=on-failure
   RestartSec=5
   TimeoutStopSec=20
   KillMode=process

   [Install]
   WantedBy=multi-user.target
   ```
   *Explanation of flags*:
   * `-nobrowser`: Prevents Controllarr from attempting to launch an X11/Wayland browser window on startup.
   * `-data=/var/lib/controllarr/`: Points Controllarr to its dedicated persistent AppData directory for databases (`controllarr.db`), logs, and settings (`config.xml`).
   * `UMask=0002`: Ensures imported ROMs and media assets are group-writable.

3. Reload systemd, enable the service to start automatically on boot, and start it immediately:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now controllarr
   ```

4. Verify service status and inspect real-time application logs:
   ```bash
   # Check service status
   sudo systemctl status controllarr

   # Follow live application log output
   sudo journalctl -u controllarr -f
   ```

5. Open your web browser and navigate to:
   ```text
   http://localhost:7050
   ```
   *(Or replace `localhost` with your Linux server's LAN IP address).*

---

## 4. Installation on Windows

### Option A: Standalone Executable
1. Download `Controllarr.win-x64.zip` from GitHub Releases.
2. Extract to `C:\ProgramData\Controllarr` or your preferred location.
3. Run `Controllarr.exe --nobrowser` (or `Controllarr.Console.exe --nobrowser`).
4. Open your browser and navigate to `http://localhost:7050`.

### Option B: Building from Source (Windows)
```powershell
# 1. Clone and navigate to repository
git clone https://github.com/12thirtyfour/Controllarr.git
cd Controllarr

# 2. Build the React frontend SPA
corepack enable
yarn build

# 3. Build the .NET backend solution
dotnet build src/Controllarr.sln --configuration Release

# 4. Launch the application
.\_output\net10.0\Controllarr.Console.exe --nobrowser
```

### Option C: Windows Service
To run Controllarr as a silent background Windows Service:
```powershell
# From an administrative PowerShell prompt:
.\ServiceInstall.exe
Start-Service Controllarr
```

---

## 5. Database Selection: SQLite vs. PostgreSQL

Controllarr features a dual-database architecture:

| Database | Best For | Configuration |
|---|---|---|
| **SQLite (Default)** | Single-user setups, local drives, standard libraries | Zero-config. Automatically creates `controllarr.db` in AppData. |
| **PostgreSQL (v16–18)** | Massive libraries (10,000+ titles), remote NAS, network-attached drives | High concurrency and rapid indexing. |

### Configuring PostgreSQL
To use PostgreSQL, edit `config.xml` (located in your AppData directory) before starting Controllarr:
```xml
<Config>
  <Port>7050</Port>
  <PostgresUser>controllarr_user</PostgresUser>
  <PostgresPassword>YourSecurePassword</PostgresPassword>
  <PostgresHost>localhost</PostgresHost>
  <PostgresPort>5432</PostgresPort>
  <PostgresMainDb>controllarr_main</PostgresMainDb>
  <PostgresLogDb>controllarr_log</PostgresLogDb>
</Config>
```
Controllarr will automatically apply all schema migrations (Migrations 237–241+) on first launch.

---

## 6. Reverse Proxy Configuration

If hosting Controllarr behind a reverse proxy (e.g., `https://games.yourdomain.com`), configure URL rewriting and WebSocket support for SignalR:

### Nginx Example
```nginx
server {
    listen 80;
    server_name games.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:7050;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        # WebSocket support for SignalR events
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 86400;
    }
}
```

### Caddy Example
```caddy
games.yourdomain.com {
    reverse_proxy 127.0.0.1:7050
}
```
