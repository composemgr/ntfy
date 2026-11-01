## 👋 Welcome to ntfy 🚀

ntfy - Self-hosted push notification service

## 📋 Description

ntfy is a lightweight push notification service. Clients subscribe to topics
over HTTP or receive them as a websocket stream, and the server delivers
notifications from shell scripts, cron jobs, or any HTTP client. This stack
runs the server with its own SQLite-backed user and topic database.

## 🚀 Services

- **app**: binwiederhier/ntfy:latest

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/ntfy/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/ntfy" ~/.local/srv/docker/ntfy
cd ~/.local/srv/docker/ntfy
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install ntfy
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
APP_ORG_NAME=ntfy
EMAIL_SERVER_MAIL_FROM=no-reply@example.com
EMAIL_SERVER_HOST=172.17.0.1
EMAIL_SERVER_PORT=587
```

The stack ships with `NTFY_AUTH_DEFAULT_ACCESS: deny-all`, so every topic
requires a credential until you publish one explicitly. `NTFY_ENABLE_SIGNUP`
is `false`, so accounts are created from the CLI.

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64275` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64275

Create the first account and subscribe to a topic:

```bash
docker compose --env-file .env exec app ntfy user add
docker compose --env-file .env exec app ntfy access your-topic my-user read-write
```

## 📂 Volumes

- `./volumes/data/ntfy/lib` - User and topic database
- `./volumes/data/ntfy/cache` - Message cache
- `./volumes/config/ntfy` - Configuration files

## 🔐 Security

- `NTFY_AUTH_DEFAULT_ACCESS` is `deny-all`; publish topics explicitly rather
  than relaxing it to `read-write`
- `NTFY_ENABLE_SIGNUP` is `false` so accounts cannot be created over the API
- `NTFY_BEHIND_PROXY` is `true`, which trusts `X-Forwarded-For`. Only enable
  it when a reverse proxy is actually in front, or clients can spoof their
  source address
- Configure HTTPS using a reverse proxy (nginx, traefik, caddy)
- Regularly update Docker images for security patches
- Backup your data regularly

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
