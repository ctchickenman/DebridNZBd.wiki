DebridNZBd implements the qBittorrent WebUI API (v2) at `/api/v2/`, allowing
3rd-party torrent management clients (Transdroid, qBittorrent Remote, etc.) to
connect and manage downloads through Torbox.

## Authentication

The qBittorrent API uses a completely separate authentication mechanism from the SABnzbd API:

_See the [qBittorrent Auth Flow diagram](https://github.com/ctchickenman/DebridNZBd/blob/main/docs/qbit-auth-flow.svg) in the repository._

1. **Login** — `POST /api/v2/auth/login` with `username` and `password`
   - Validates against `misc.username` and `misc.password`
   - On success: returns `Ok.` with `Set-Cookie: SID=<40-hex>; Path=/; HttpOnly; SameSite=Lax`
   - On failure: returns `Fails.` with HTTP 403
   - Rate limited: max 5 failures per minute per IP
2. **Session validation** — All `/api/v2/` endpoints (except login) require a valid SID cookie
   - Sessions expire after 1 hour of inactivity
   - Validated via `require_sid` FastAPI dependency
3. **CSRF protection** — Non-GET requests require `Referer` or `Origin` header matching `Host`
   - Login endpoint is exempt from CSRF checks
   - Enforced via `require_csrf` FastAPI dependency

## API Endpoints

The `api/qbittorrent/` package implements all endpoints under `/api/v2/`.

### Auth

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/auth/login` | POST | Login with username/password, get SID cookie |
| `/auth/logout` | GET/POST | Destroy SID session |

### App

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/app/version` | GET | Emulated qBittorrent version (default: 4.6.3) |
| `/app/webapiVersion` | GET | Emulated WebAPI version (default: 2.11.2) |
| `/app/preferences` | GET | Application preferences |
| `/app/setPreferences` | POST | Update preferences |
| `/app/defaultSavePath` | GET | Default download directory |

### Torrents

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/torrents/info` | GET | List torrents with filter/sort/pagination |
| `/torrents/add` | POST | Add magnet/URL/file |
| `/torrents/stop` | POST | Pause torrent (local-only) |
| `/torrents/start` | POST | Resume paused torrent |
| `/torrents/delete` | POST | Delete torrent (local + Torbox) |
| `/torrents/properties` | GET | Detailed torrent info (stubbed) |
| `/torrents/files` | GET | File list from Torbox |
| `/torrents/trackers` | GET | Minimal stub tracker list |
| `/torrents/reannounce` | POST | Reannounce via Torbox |
| `/torrents/categories` | GET | List categories |
| `/torrents/createCategory` | POST | Create category |
| `/torrents/removeCategories` | POST | Delete categories |
| `/torrents/setCategory` | POST | Assign category to torrent |
| `/torrents/tags` | GET | List all tags |
| `/torrents/addTags` | POST | Add tags to torrent |
| `/torrents/removeTags` | POST | Remove tags from torrent |
| `/torrents/createTags` | POST | No-op (tags exist when assigned) |
| `/torrents/deleteTags` | POST | Remove tag from all torrents |

### Transfer

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/transfer/info` | GET | Global speed stats |
| `/transfer/downloadLimit` | GET/POST | Read/write download speed limit |
| `/transfer/uploadLimit` | GET | Always 0 (debrid = no upload) |
| `/transfer/speedLimitsMode` | GET | Always 0 (normal mode) |
| `/transfer/toggleSpeedLimitsMode` | POST | No-op |

### Sync

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/sync/maindata` | GET | Full snapshot with rid counter |
| `/sync/torrentPeers` | GET | Stubbed (no peers in debrid) |

### Stubbed Endpoints

The following endpoints accept requests and return 200/no-op:

`filePrio`, `setDownloadLimit` (per-torrent), `setUploadLimit` (per-torrent), `setShareLimits`,
`setLocation`, `rename`, `setForceStart`, `setSuperSeeding`, `toggleSequentialDownload`,
`toggleFirstLastPiecePrio`, `setAutoManagement`, `increasePrio`, `decreasePrio`, `topPrio`,
`bottomPrio`, `addTrackers`, `editTracker`, `removeTrackers`, `addPeers`

The following return empty JSON:

`downloadLimit` (per-torrent), `uploadLimit` (per-torrent), `webseeds`, `pieceStates`, `pieceHashes`

## Key Design Points

- **Independent auth**: The qBittorrent `/api/v2/` prefix bypasses the SABnzbd auth middleware (which only intercepts exact `/api`). SID validation is handled by the `require_sid` dependency.
- **Local-only pause**: Torbox doesn't support pausing individual torrents. When `torrents/stop` is called, the job status is set to `Paused` locally in SQLite. The state-sync poller skips `Paused` jobs to prevent overwriting the local state.
- **Hash-based identification**: qBittorrent uses info hashes to identify torrents. For torrent-type jobs, the `torbox_hash` field is used directly. For usenet/webdl jobs, a SHA-1 hash of the `nzo_id` is synthesized.
- **Type-based API separation**: The qBittorrent API only shows torrent-type jobs. Usenet jobs are shown in the SABnzbd API, and webdl jobs are processed in the background but hidden from both APIs. The web UI shows all types. Actions (delete, pause, resume) work across all types by hash regardless of which API is used.
- **Session timeout**: SID cookies expire after 1 hour of inactivity. Login is rate-limited to 5 failures per minute per IP.
- **Stalled download detection**: Downloads with no progress for 60+ seconds are detected as stalled by the state sync poller and shown with `stalledDL` state. Automatic and manual retries are **CDN-aware**: if the download is already completed/cached/seeding on Torbox (available for CDN download), the retry transitions the job to `Fetching` so the CDN processor re-downloads the file locally. Only if the download is still in progress on Torbox does the retry fall back to Reannounce (torrents) or Resume (usenet). Second automatic retry deletes and re-submits the download. Manual retry is available via the `?mode=retry_stalled` SABnzbd API endpoint or the web UI retry button.
- **Speed tracking**: Download speed is computed from `sizeleft` changes between poll cycles. This enables the qBittorrent API to correctly distinguish between `downloading` (active, speed > 0) and `stalledDL` (no progress) states.

## State Mapping

DebridNZBd status values are translated to qBittorrent states for API responses:

| DebridNZBd Status | qBittorrent State | Notes |
|---|---|---|
| Queued | `queuedDL` | Waiting in Torbox queue |
| Downloading (speed > 0) | `downloading` | Active download |
| Downloading (speed = 0) | `stalledDL` | Download started but stalled |
| Stalled (locally detected) | `stalledDL` | No progress for 60+ seconds |
| Paused | `pausedDL` | Locally paused only |
| Fetching | `moving` | CDN download in progress |
| Complete | `uploading` | qBittorrent convention for completed+seeding |
| Failed | `error` | Download failed |

### Filter Mapping

The `filter` parameter in `/torrents/info` is translated as follows:

| Filter | Matches qBittorrent States |
|--------|---------------------------|
| `all` | All states |
| `downloading` | `downloading`, `stalledDL` |
| `completed` | `uploading` |
| `stopped` | `pausedDL` |
| `active` | `downloading`, `stalledDL`, `uploading` |
| `error` | `error` |

## Configuration

qBittorrent-related settings are stored in the `torbox` config section:

| Section | Key | Default | Description |
|---|---|---|---|
| `torbox` | `qbit_dl_limit` | `0` | Download speed limit in bytes/s (0 = unlimited) |
| `torbox` | `qbit_version` | `4.6.3` | Emulated qBittorrent version string |
| `torbox` | `qbit_webapi_version` | `2.11.2` | Emulated WebUI API version string |