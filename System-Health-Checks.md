# System Health Checks

Controllarr continuously monitors your configuration, storage, downloaders, indexers, and verification catalogs. Warnings and errors appear under **System → Status** with links to the corresponding section below.

---

## General & Security

### Allowed Hosts Not Configured
You have configured Controllarr behind a custom hostname or reverse proxy, or `AllowedHosts` does not match the incoming `Host` header. Add your domain(s) under **Settings → General → Host → Allowed Hosts**.

### Invalid API Key
A configured service or client is using an invalid or missing API key. Verify the key under **Settings → General → Security**.

### Updating will not be possible to prevent deleting AppData
Controllarr's `AppData` directory is inside the application binary directory. Move `AppData` to a separate location before running the built-in updater.

### OIDC Not Configured
External OIDC authentication is enabled, but the OIDC Authority or Client ID is missing. Complete the OIDC fields under **Settings → General → Security**.

### OIDC Authority Not Secure
Your OIDC Authority URL is using `http://` instead of `https://`. Use an HTTPS identity provider endpoint in production.

### OIDC Configuration Unavailable
Controllarr could not reach the OIDC `.well-known/openid-configuration` discovery endpoint. Check network connectivity and DNS resolution.

### Password Reset Token
A password reset token file was requested or detected in `AppData`. Follow the instructions in your logs or delete the token file once finished.

### System Time Off
The host system clock differs significantly from actual UTC time. Enable NTP synchronization so scheduled RSS syncs, OIDC tokens, and TLS certificates validate properly.

---

## Storage & Platforms

### Missing Root Folder
A configured root folder path no longer exists on disk or is not mounted. Reconnect the storage volume or remove the stale root folder under **Settings → Media Management**.

### Empty Root Folder
A root folder exists but appears empty (often indicating an unmounted network share or USB drive). Verify your mount before running disk scans to avoid marking ROMs as missing.

### Platform Mount Read-Only
A platform directory is mounted read-only. Controllarr cannot import, rename, or write metadata files until write permissions are restored.

### Library Triage
Unmapped, misfiled, duplicate, or corrupt ROM files were detected inside one or more platform folders. Use the Library Index alert banner or open **Library Triage** on the affected Platform Details page to move, delete, or ignore them.

### Cannot Write Recycle Bin
Controllarr cannot write to the configured Recycling Bin directory. Check filesystem permissions or update the Recycling Bin path under **Settings → Media Management**.

### Platform Removed From Catalog
A platform in your library was retired or merged in the canonical platform catalog. Review the platform details and reassign or remove it if needed.

---

## Download Clients & Remote Paths

### No Download Client Is Available
No download clients are enabled. Configure at least one Usenet, BitTorrent, or Internet Archive client under **Settings → Download Clients**.

### Unable to Communicate With Download Client
Controllarr failed to connect to an enabled download client. Verify the host, port, credentials, and TLS settings.

### Download Clients Are Unavailable Due to Failures
One or more download clients have repeatedly failed health checks and are temporarily backed off.

### Download Client Removes Completed Downloads
Your download client is configured to auto-remove completed downloads before Controllarr can import them. Disable auto-removal in the client so Completed Download Handling can import and verify ROMs first.

### Downloads in Root Folder
Your download client is saving completed downloads directly inside a Controllarr library root folder. Use a separate `/downloads` directory to avoid premature scanning of incomplete files.

### Download Folder and Library Folder
The download folder and library root folder point to the same directory. Separate your staging/download directory from your managed ROM library root.

### Completed/Failed Download Handling
Completed Download Handling is disabled. Enable it under **Settings → Download Clients** so Controllarr automatically verifies and imports finished downloads.

### Completed Download Handling Is Disabled
Enable **Completed Download Handling** under **Settings → Download Clients** for automated post-download hash verification and library import.

### Bad Remote Path Mapping
A download client reported a path that does not match any local path on Controllarr's host. Add or fix a mapping under **Settings → Download Clients → Remote Path Mappings** (see [Settings](Settings#remote-path-mappings)).

### Docker Bad Remote Path Mapping
Inside Docker, ensure your download client container and Controllarr container share consistent volume mounts or configure a **Remote Path Mapping**.

### Bad Download Client Settings
Check your download client's category/directory settings—the reported save path is invalid or inaccessible.

### Permissions Error
Controllarr lacks read/write permissions to the download or library directory. Ensure the Controllarr process user/UID/GID owns or has read/write access to both paths.

### Remote Path File Removed
A tracked download's files disappeared from disk before Controllarr could import them.

### Remote Path Import Failed
Controllarr found the download directory via Remote Path Mapping, but importing the ROM files failed. Check **System → Logs** for the exact verification or filesystem error.

---

## Indexers, Lists & Notifications

### No Indexers Available With RSS Sync
No enabled indexers support RSS Sync. Enable RSS on at least one indexer under **Settings → Indexers**.

### No Indexers Available With Automatic Search
No enabled indexers support Automatic Search.

### No Indexers Available With Interactive Search
No enabled indexers support Interactive Search.

### Invalid Indexer Download Client Setup
An indexer is bound to a download client that is disabled, deleted, or uses an incompatible protocol.

### Jackett All Endpoint Used
Using Jackett's `/all` aggregate endpoint is discouraged because it merges categories and breaks per-indexer rate limiting. Add individual indexers instead.

### Indexers Are Unavailable Due to Failures
One or more indexers failed recent queries and are in temporary backoff. Check **Settings → Indexers** and **System → Logs**.

### Import Lists Are Unavailable Due to Failures
An enabled Import List failed to sync. Verify its configuration under **Settings → Import Lists**.

### Import List Missing Root Folder
An Import List references a root folder that no longer exists.

### Notifications Are Unavailable Due to Failures
An enabled Connection/Notification target failed repeatedly. Test the connection under **Settings → Connect**.

### Library Integrity Issues (Bit-Rot / Missing Files)
The monthly **Library Integrity Check** (`LibraryIntegrityCheckCommand`, also runnable on-demand from **System → Tasks**) re-hashes ROM files on disk against their stored `ReleaseHash` and runs `chdman verify` on `.chd` disc containers. If a file is missing or its checksum/container verification fails, inspect the reported file paths in **System → Status** or **Library Triage**.

---

## Network & Updates

### Proxy Failed Resolve IP
Controllarr could not resolve the configured HTTP/SOCKS proxy hostname.

### Proxy Failed Test
The configured proxy failed a connectivity test under **Settings → General → Proxy**.

### Cannot Install Update Because Startup Folder Is Not Writable
Controllarr does not have write permission to its own installation directory for self-updating.

### Cannot Install Update Because User Does Not Have Permissions
Run updates with a user that owns the Controllarr installation directory, or update via your OS package manager / Docker image.

### New Update Is Available
A newer version of Controllarr is available on GitHub Releases. Review **System → Updates** to install it.

### Package Maintainer Message
A custom status message set by your OS/Docker package maintainer.
