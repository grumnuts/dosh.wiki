# Installation

Dosh runs as a single Docker container. There is no separate database server — everything is stored in a SQLite file on a named volume.

## Requirements

- Docker and Docker Compose
- A machine with at least 256 MB RAM
- Supported architectures: `amd64`, `arm64`

## docker-compose.yml

```yaml
services:
  dosh:
    image: grumnuts/dosh:latest
    ports:
      - "3000:3000"
    volumes:
      - dosh_data:/data
    environment:
      SECRET_KEY: your-secret-key-here
      TZ: Australia/Sydney

volumes:
  dosh_data:
```

Start with:

```bash
docker compose up -d
```

Then open **http://localhost:3000**.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | — | **Required.** Used to sign session cookies and hash stored sessions. Use a long, random string. The container refuses to start without it. Changing it signs everyone out. |
| `TZ` | `UTC` | Timezone used to work out "today" for week boundaries and default transaction dates. E.g. `Australia/Sydney`, `America/New_York`, `Europe/London`. |
| `PORT` | `3000` | Port the server listens on inside the container. |
| `HOST` | `0.0.0.0` | Interface the server binds to. |
| `DB_PATH` | `/data/dosh.db` | Path to the SQLite database file. Keep it on the `/data` volume so it persists. |
| `TRUST_PROXY` | `loopback,linklocal,uniquelocal` | Which proxies may set `X-Forwarded-For` / `X-Forwarded-Proto`. The default trusts proxies on the same host or a private network. Set to a comma-separated list of IPs/CIDRs, or `true` to trust any. See [Reverse Proxy](#reverse-proxy). |
| `LOG_LEVEL` | `info` | Fastify log level: `fatal`, `error`, `warn`, `info`, `debug`, `trace`. |

> **Important:** Set `TZ` to your local timezone. Without it the container runs in UTC, so "today" (and therefore the current week and period) can be a day out.

## Generating a SECRET_KEY

```bash
openssl rand -base64 48
```

## Updating

Pull the latest image and recreate the container:

```bash
docker compose pull
docker compose up -d
```

Database migrations run automatically on startup — no manual steps needed.

## Health Check

`GET /api/setup/status` needs no login and returns `200` once the server is up, so it works as a container health check:

```yaml
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/api/setup/status"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## Backups

All data — including receipt attachments — lives in the SQLite database on the volume. The database runs in WAL mode, so recent changes may still be in the `dosh.db-wal` file next to it. Stop the container before copying so everything is written to `dosh.db`:

```bash
docker compose stop dosh
docker run --rm -v dosh_data:/data -v $(pwd):/backup alpine \
  cp /data/dosh.db /backup/dosh-backup.db
docker compose start dosh
```

Or, if you know the volume path on your host:

```bash
cp /var/lib/docker/volumes/dosh_data/_data/dosh.db ./dosh-backup.db
```

If you copy while the container is running, copy `dosh.db-wal` and `dosh.db-shm` as well.

## Reverse Proxy

Dosh works behind any reverse proxy (nginx, Caddy, Traefik). Example Caddy config:

```
dosh.example.com {
    reverse_proxy localhost:3000
}
```

Ensure your proxy forwards the `X-Forwarded-For` header if you want accurate IP logging and login throttling. Session cookies are marked `Secure` when the request arrives over HTTPS, so also forward `X-Forwarded-Proto` when TLS terminates at the proxy.

Dosh only trusts these headers from loopback and private-network addresses, which covers a proxy on the same host or Docker network. If your proxy connects from a public address, set `TRUST_PROXY` to its IP or CIDR. If the Audit Log shows your proxy's address instead of client IPs, this is the setting to check.

## Security

- **First user:** create your first user straight after installing. Until a user exists, anyone who can reach the app can claim it.
- **Logins** are throttled after repeated failures (10 per IP and 50 per username per 15 minutes).
- **Sessions** are stored hashed with `SECRET_KEY`, so a copy of the database can't be used to sign in.
- **Requests from other sites** that would change data are rejected, and pages are served with security headers (Content-Security-Policy, X-Frame-Options, nosniff).
- **Receipts** are checked by their file contents on upload.
