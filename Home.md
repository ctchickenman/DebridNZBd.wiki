# DebridNZBd Wiki

Welcome to the DebridNZBd documentation wiki.

DebridNZBd is a SABnzbd-compatible API server that routes downloads through the Torbox debrid service. It also implements the qBittorrent WebUI API for torrent management client integration. Downloads that stall (no progress for 60+ seconds) are automatically detected and retried.

## Wiki Pages

- **[[Architecture]]** — System architecture, components, database schema, and API reference
- **[[Download-Workflow]]** — How downloads flow from client request to local disk
- **[[Security-Audit]]** — OWASP security audit findings and remediation status
- **[[Web-Authentication]]** — Three auth systems and the setup wizard flow
- **[[Torbox-Client]]** — Torbox API client adapter reference
- **[[qBittorrent-Compatibility]]** — qBittorrent WebUI API endpoint mapping
- **[[CLI-Reference]]** — Command-line subcommands (run, reset-password)
- **[[Docker-Deployment]]** — Docker image, entrypoint, volumes, and permissions
- **[[Dead-Code]]** — Identified dead code and cleanup notes

## Quick Links

- **Repository:** https://github.com/ctchickenman/DebridNZBd
- **Docker Image:** `ghcr.io/ctchickenman/debridnzbd:latest`
- **Report Issues:** https://github.com/ctchickenman/DebridNZBd/issues

## Docker Quick Start

```bash
docker compose up -d
```

The container starts as root to fix volume ownership, then drops to UID 1000 (`debridnzbd`). Do **not** set `--user` or `user:` — this bypasses the entrypoint's privilege drop. See [[Docker-Deployment]] for details.