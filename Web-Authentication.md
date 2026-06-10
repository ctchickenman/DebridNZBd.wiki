DebridNZBd supports three independent authentication systems, each serving a different API surface:

- **SABnzbd API** — API key-based (see [[SABnzbd API Authentication]])
- **qBittorrent API** — Cookie-based SID sessions (see [[qBittorrent-Compatibility]])
- **Web UI** — Cookie-based session authentication (this page)

## SABnzbd API Authentication

Two levels, matching SABnzbd:

1. **API Key** — Full access to all API modes and configuration
2. **NZB Key** — Restricted to adding NZBs and checking queue status only

Both are auto-generated UUIDs on first run and stored in the `config` table.
Validated via `apikey` parameter in query string or POST body.

## qBittorrent API Authentication

Cookie-based SID (Session ID) authentication, separate from SABnzbd keys:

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

## Web UI Session Authentication

Cookie-based session authentication for the browser interface:

1. **Login** — `POST /login` with `username` and `password`
   - Validates against `misc.username` and `misc.password` using constant-time comparison
   - On success: creates session, sets `web_session` cookie (48-hex, 192-bit random token)
   - On failure: re-renders login page with error message
   - Rate limited: 10 failed attempts per IP per 5-minute window
2. **Session validation** — All web pages (except exempt paths) require a valid `web_session` cookie
   - Sessions expire after 8 hours of inactivity (last-access tracking)
   - Cookie flags: `HttpOnly`, `SameSite=Lax`, conditional `Secure` (when HTTPS enabled)
3. **Exempt paths** — The following paths bypass web UI session auth (they have their own auth):
   - `/api` — SABnzbd API key auth
   - `/api/v2/*` — qBittorrent SID auth
   - `/static/*` — public static assets
   - `/login`, `/logout` — must be accessible without auth
4. **Trusted network bypass** — CIDR ranges configured in `misc.trusted_networks` bypass web UI auth
   - Parsed and cached for 60 seconds using Python's `ipaddress` module
   - **Disabled when temporary credentials are active** (setup must be completed first)
5. **Middleware flow:**
   1. Exempt paths → pass through
   2. Trusted network bypass (only if `temp_credentials` is NOT active)
   3. No credentials configured (both empty) → allow (backward compatible)
   4. Valid session → check `setup_complete`
   5. If `setup_complete == "0"` and path != `/setup` → redirect to `/setup` (GET) or 403 (non-GET)
   6. No session → redirect GET to `/login`, return 403 for non-GET

## First-Run Setup Wizard

When DebridNZBd starts with no `misc.username` and `misc.password` configured:

1. **Temporary credentials generated** — `admin` + random 16-char password
2. **Flags set** — `misc.temp_credentials = "1"`, `misc.setup_complete = "0"`
3. **Credentials displayed in log** — Prominently formatted for easy discovery
4. **User logs in** — With temp credentials, redirected to `/setup`
5. **Setup wizard** — Must set permanent username (≥3 chars), password (≥6 chars), and optionally trusted networks
6. **Completion** — `set_web_credentials()` stores new credentials, clears `temp_credentials`, sets `setup_complete = "1"`
7. **New session created** — Old temp session destroyed, new session with permanent credentials

The `misc.username` and `misc.password` keys are restricted — they cannot be changed via `config.set()` or the SABnzbd API. They can only be changed through:
- The setup wizard (`/setup`)
- The `config.set_web_credentials()` method
- The General config page (which calls `set_web_credentials()` internally)
- The `reset-password` CLI subcommand

## CLI Password Recovery

If web UI credentials are lost, the `reset-password` subcommand provides command-line recovery:

```bash
# Generate temporary credentials (like first launch)
python -m debridnzbd reset-password --temp --db-path /data/admin/debridnzbd.db

# Set permanent credentials directly
python -m debridnzbd reset-password -u myuser -p mypassword --db-path /data/admin/debridnzbd.db

# Interactive (prompts for password)
python -m debridnzbd reset-password -u myuser --db-path /data/admin/debridnzbd.db
```

The command opens the database, runs migrations, seeds defaults, and either calls `generate_temp_credentials()` or `set_web_credentials()`. It validates username (≥3 chars) and password (≥6 chars) before touching the database.

See [[CLI-Reference]] for full CLI usage details.

## Trusted Networks

CIDR ranges configured in `misc.trusted_networks` (comma-separated) allow requests from matching IPs to bypass web UI authentication:

- Example: `192.168.1.0/24, 10.0.0.0/8` allows all IPs in those subnets
- Supports both IPv4 and IPv6 CIDR ranges
- Parsed networks are cached for 60 seconds (refreshed on next request)
- Disabled when temporary credentials are active — setup must be completed first
- Can be set during setup wizard or in General config settings

## Session Cookie Details

| Property | Value |
|----------|-------|
| Name | `web_session` |
| Value | 48 hex characters (192-bit random token) |
| Flags | `HttpOnly`, `SameSite=Lax`, `Secure` (when HTTPS enabled) |
| Timeout | 28800 seconds (8 hours) of inactivity |

## Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/login` | GET | Login page |
| `/login` | POST | Authenticate and create session (redirects to `/setup` if setup incomplete) |
| `/setup` | GET | Setup wizard page (requires valid session) |
| `/setup` | POST | Complete setup wizard, set permanent credentials |
| `/logout` | GET/POST | Destroy session |

_See the [Web Auth Flow diagram](https://github.com/ctchickenman/DebridNZBd/blob/main/docs/web-auth-flow.svg) in the repository._