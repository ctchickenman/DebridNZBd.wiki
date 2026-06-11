## Docker Deployment

The Docker image uses a multi-stage build pattern:

1. **Builder stage** — Installs the package and dependencies into a virtual environment at `/opt/debridnzbd`
2. **Runtime stage** — Copies the venv into a minimal `python:3.12-slim-bookworm` image, installs `gosu` for privilege dropping

### Entrypoint and Privilege Management

The container starts as root via `docker-entrypoint.sh`:

1. **Fix ownership and permissions** — `chown -R debridnzbd:debridnzbd /data` ensures the named volume is writable by the application user. Then `chmod -R a+rwX /data` always runs as a safety net — on restricted filesystems (NFS with `root_squash`, CIFS/SMB, FAT32), `chown` may silently fail (returning exit code 0 without changing ownership), so the `chmod` ensures directories are traversable and files are writable regardless.
2. **Drop privileges** — The entrypoint tries multiple methods to switch to UID 1000 (`debridnzbd`):
   - **gosu** — preferred, proper signal handling and exit code forwarding
   - **setpriv** — `util-linux`, works in most environments where gosu is blocked
   - **su** — POSIX fallback, available everywhere
   - If all methods fail (e.g., rootless Docker, Podman), it logs a warning and continues as root
3. **Execute** — `exec` replaces the shell process with the application, preserving signal handling (SIGTERM for graceful shutdown).

### Important Notes

- **Do not set `--user` or `user:` in Docker/Docker Compose** — this would prevent the entrypoint from running as root, breaking the ownership fix and privilege drop.
- **Host bind mounts** — For host directories bind-mounted to `/data` or `/data/downloads`, ensure they are writable by UID 1000:
  ```bash
  chown -R 1000:1000 /path/to/downloads
  ```
- **Named volumes** — Work automatically; the entrypoint fixes ownership and permissions on every container start.
- **Restricted filesystems** — On filesystems that don't support Unix ownership (NFS with `root_squash`, SMB/CIFS, FAT32), `chown` silently fails and `chmod` ensures accessibility. The `admin/` directory is created with `0o755` permissions first, then tightened to `0o700` if the filesystem supports it. The app also handles `PermissionError` on `Path.exists()` calls gracefully, logging warnings and attempting to proceed.

### Docker Compose

```yaml
services:
  debridnzbd:
    image: ghcr.io/ctchickenman/debridnzbd:latest
    container_name: debridnzbd
    ports:
      - "8080:8080"
    volumes:
      - debridnzbd-data:/data
      - /path/to/downloads:/data/downloads
    environment:
      - TZ=UTC
    restart: unless-stopped

volumes:
  debridnzbd-data:
```

### Directory Structure

| Path | Owner | Permissions | Purpose |
|------|-------|-------------|---------|
| `/data` | debridnzbd:debridnzbd | 0755 | Base data directory |
| `/data/admin` | debridnzbd:debridnzbd | 0755 → 0700 | Database and config (tightened to owner-only when possible) |
| `/data/admin/debridnzbd.db` | debridnzbd:debridnzbd | 0600 | SQLite database (owner-only) |
| `/data/downloads/incomplete` | debridnzbd:debridnzbd | 0755 | Active downloads |
| `/data/downloads/complete` | debridnzbd:debridnzbd | 0755 | Completed downloads |
| `/data/logs` | debridnzbd:debridnzbd | 0755 | Application logs |
| `/data/scripts` | debridnzbd:debridnzbd | 0755 | Post-processing scripts |

### CLI Commands in Docker

```bash
# Generate temporary credentials
docker exec -it debridnzbd python -m debridnzbd reset-password --temp

# Set permanent credentials
docker exec -it debridnzbd python -m debridnzbd reset-password -u myuser -p mypassword
```

### Troubleshooting

**Permission denied errors:**

If you see `PermissionError: [Errno 13] Permission denied: 'admin/debridnzbd.db'` in the container logs:

1. The entrypoint script should fix this automatically on restart by fixing `/data` ownership
2. On restricted filesystems (NFS, SMB/CIFS), the entrypoint will make `/data` world-writable as a fallback
3. For host bind mounts, ensure the host directory is writable by UID 1000:
   ```bash
   chown -R 1000:1000 /path/to/host/data
   docker compose restart debridnzbd
   ```

**"operation not permitted" when switching user:**

If you see `error: failed switching to "debridnzbd": operation not permitted` in the container logs, your container runtime is blocking `setuid`/`setgid` syscalls. This can happen in rootless Docker, Podman, or environments with restrictive seccomp/AppArmor profiles. The entrypoint script will automatically fall through to alternative privilege-dropping methods. If all methods fail, it will run as root with a warning.