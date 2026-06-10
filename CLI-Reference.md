DebridNZBd provides a command-line interface with two subcommands: `run` for starting the server, and `reset-password` for credential recovery.

## Starting the Server

### `debridnzbd run`

```
debridnzbd run [--host HOST] [--port PORT]
```

Starts the DebridNZBd server. This is the default subcommand — running `debridnzbd` without arguments is equivalent to `debridnzbd run`.

**Options:**

| Flag | Default | Description |
|------|---------|-------------|
| `--host` | `0.0.0.0` | Host address to bind to |
| `--port` | `8080` | Port number to listen on |

**Examples:**

```bash
# Start with defaults (0.0.0.0:8080)
debridnzbd run

# Bind to localhost on a custom port
debridnzbd run --host 127.0.0.1 --port 9090

# Equivalent (run is the default subcommand)
python -m debridnzbd --host 127.0.0.1 --port 9090
```

## Resetting Credentials

### `debridnzbd reset-password`

```
debridnzbd reset-password [-u USER] [-p PASS] [--temp] [--db-path PATH]
```

Resets web UI credentials. This is useful for password recovery when you cannot access the web interface. The command directly modifies the SQLite database, so the server does not need to be running.

**Options:**

| Flag | Description |
|------|-------------|
| `-u`, `--username` | New username (must be ≥3 characters) |
| `-p`, `--password` | New password (must be ≥6 characters). If omitted, will be prompted interactively. |
| `--temp` | Generate temporary credentials instead of setting permanent ones (like first launch) |
| `--db-path` | Path to the SQLite database file. Defaults to the standard location within the admin directory. |

**Behavior:**

- Opens the database, runs any pending migrations, and seeds defaults
- If `--temp` is used: calls `generate_temp_credentials()`, which sets username to `admin` and generates a random 16-character password, then sets `temp_credentials=1` and `setup_complete=0`
- If `-u` and `-p` are provided: calls `set_web_credentials()`, which stores the permanent credentials and sets `setup_complete=1`
- If `-u` is provided but `-p` is omitted: prompts for the password interactively (hidden input)
- Validates username (≥3 chars) and password (≥6 chars) before modifying the database

**Examples:**

```bash
# Generate temporary credentials (like first launch)
# The generated credentials are printed to stdout
debridnzbd reset-password --temp --db-path /data/admin/debridnzbd.db

# Set permanent credentials directly
debridnzbd reset-password -u myuser -p mypassword --db-path /data/admin/debridnzbd.db

# Set username and be prompted for password interactively
debridnzbd reset-password -u myuser --db-path /data/admin/debridnzbd.db

# Use default database path
debridnzbd reset-password --temp
```

## Related Pages

- [[Web-Authentication]] — Details on the three authentication systems (SABnzbd API keys, qBittorrent SID sessions, Web UI sessions)
- [[qBittorrent-Compatibility]] — qBittorrent API authentication and endpoint reference