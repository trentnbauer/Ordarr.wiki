# Configuration

Native defaults are `127.0.0.1:8080` and persistent storage in `./data`. Docker Compose uses `/data` inside its named volume.

| Variable | Native default | Purpose |
| --- | --- | --- |
| `ORDARR_ADDR` | `127.0.0.1:8080` | HTTP listen address; Compose uses `0.0.0.0:8080` inside container |
| `ORDARR_DATA_DIR` | `./data` | Persistent SQLite directory; Compose uses `/data` |
| `ORDARR_SECURE_COOKIES` | `false` | Set `true` for access through HTTPS |
| `ORDARR_BIND_IP` | `127.0.0.1` | Compose host publication address |
| `ORDARR_PORT` | `8080` | Compose host port |
| `TZ` | `Etc/UTC` in Compose | Runtime time zone |

Before exposing beyond a trusted local connection, put Ordarr behind an HTTPS reverse
proxy and enable secure cookies. Preserve the original `Host` header. Ordarr does not
trust `X-Forwarded-*` headers; secure-cookie configuration explicitly indicates HTTPS
for form-origin checks. There is no public registration, password recovery, or password
change UI yet. Keep credentials in a password manager. Losing the password currently
requires restoring a known usable backup or a separate recovery implementation; do not
remove the database to reset authentication on an instance with data you need.

Sessions expire after 24 hours, are hashed in SQLite and revoked on logout. At most 20
sessions are retained. Authentication POSTs are limited to five per source IP per minute;
behind a reverse proxy clients share the proxy's limit. Limits reset on restart. Logs
contain fixed lifecycle/error events, never request bodies, credentials, or cookies.
