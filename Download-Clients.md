# Download Clients

Controllarr connects to direct HTTPS archives, Usenet downloaders, and BitTorrent clients to manage active downloads, report live speeds and progress in the Activity Queue, and automatically import completed files into your library.

---

## 1. Supported Clients

### Direct HTTPS Client
* **Internet Archive (InternetArchive)**: Built-in concurrent streaming HTTPS downloader with automated S3 credential and archive URL resolution from the configured Internet Archive Indexer, real-time throughput calculation, Activity Queue progress reporting, optional full game package downloading, and automated post-download library import.

### Usenet Clients
* **SABnzbd**: Full support for categories, priority queues, and API status monitoring.
* **NZBGet**: Seamless integration with post-processing scripts.

### Torrent Clients
* **qBittorrent**: Fast, reliable integration via WebUI API.
* **Transmission**: Lightweight RPC connection.
* **Deluge**: Connects via Web plugin API.
* **rTorrent / ruTorrent**: Connects via XML-RPC.

---

## 2. Configuration & Category Management

To prevent Controllarr downloads from mingling with movies, music, or television shows, configure a dedicated category or working directory in your download client:

1. In Controllarr, navigate to **Settings** → **Download Clients**.
2. Click **+** and choose your client (e.g., *Internet Archive*, *qBittorrent*, or *SABnzbd*).
3. Enter your connection details:
   * **Host / URL**: IP address, hostname, or archive base URL.
   * **Port**: Client's web UI port (e.g., `8080` for qBittorrent, `8085` for SABnzbd).
   * **Credentials**: Username and password / API Key / S3 keys.
   * **Category**: Set to **`ROMs`** (default) or custom categories such as **`games`** or **`controllarr`**.
4. Click **Test** to ensure Controllarr can communicate with your client, then click **Save**.
   * **Allow Full Game Packages** (*Internet Archive only*): When enabled (default), permits Controllarr to acquire full platform sets (.zip / .7z / HTGDB / SMDB / 1G1R) from Internet Archive when a significant portion of a platform library is missing.

---

## 3. Completed Download Handling & Activity History

Controllarr monitors active downloads continuously (and triggers immediate refreshes when built-in HTTPS downloads complete):

1. **Activity → Queue**: Displays queued and active downloads across all protocols (`https`, `nzb`, `torrent`), including a live progress bar, remaining time, and real-time download speed (e.g., `00:45 (11.4 MB/s)`).
2. **Automated Ingestion & Moving**: As soon as a download finishes:
   * Controllarr detects the completed ROM, archive, or disc image.
   * Moves or copies the verified ROM into your configured `{Platform Title}/{Region}/{Game Title}` library path (or applies platform-aware compression if **Enable Compression** is checked on the platform).
   * **Pipelined Concurrent Imports (`MaxConcurrentImports`)**: Configurable under **Settings → Download Clients** (default `2`, range `1–8`). Independent pending imports extract and hash-verify in parallel while heavy multi-threaded `chdman`/`dolphin-tool` disc compression is serialized so the next game prepares while the current disc compresses.
   * Synchronizes any configured **Virtual Libraries** if automatic sync on refresh is enabled.
3. **Activity → History**: Logs every `Grabbed`, `DownloadFolderImported` (downloaded and moved), `RomFileDeleted`, and `DownloadFailed` action across HTTPS, Usenet, and BitTorrent clients alike.
