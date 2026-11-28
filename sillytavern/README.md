# SillyTavern

Standalone SillyTavern service using the official image from GitHub Container Registry.

## Start

From this directory:

```bash
cp .env.example .env
```

Set `PUID` and `PGID` in `.env` to the values reported by `id -u` and
`id -g` for the host account that should own the persistent files. Then run:

```bash
mkdir -p config data plugins extensions
docker compose pull
docker compose up -d
docker compose logs -f sillytavern
```

Open **http://127.0.0.1:8000** by default. Change `SILLYTAVERN_PORT` in
`.env` to use another local port.

## llama.cpp backend

The service uses host networking deliberately. This allows SillyTavern's
server-side API requests to reach a llama.cpp server listening on the host at
`127.0.0.1:1234`, without changing llama.cpp's bind address or publishing its
API to the LAN.

In SillyTavern, configure an OpenAI-compatible backend with this base URL:

```text
http://127.0.0.1:1234/v1
```

Use the API key configured in llama.cpp, or the placeholder expected by your
server when authentication is disabled. The model and generation settings are
managed in SillyTavern, not in this Compose file.

## Networking and security

- `network_mode: host` is required for direct access to host-loopback services
  such as the local llama.cpp server.
- SillyTavern is explicitly configured to listen on `127.0.0.1`, not
  `0.0.0.0`. It is therefore available on this machine only.
- Host networking has no Compose `ports` mapping. The application binds
  directly to `127.0.0.1:${SILLYTAVERN_PORT:-8000}`.
- Keep SillyTavern's default whitelist protection enabled. Do not bind it to
  all interfaces or expose it directly to the Internet. For remote use, prefer
  a VPN and configure authentication and access controls before changing the
  listen address.
- Do not put API keys or personal configuration in Git. The local `.env`,
  configuration, character data, plugins, and extensions are ignored.

## Persistence

- `config/`: server configuration, including `config.yaml`.
- `data/`: characters, chats, user settings, and other SillyTavern data.
- `plugins/`: server plugins.
- `extensions/`: third-party UI extensions.

Back up these directories before major updates or migrations.

## Health and updates

The official image's heartbeat healthcheck is enabled at a 30-second interval.
Check status with:

```bash
docker compose ps
docker inspect --format='{{.State.Health.Status}}' sillytavern
```

Update to the current stable image with:

```bash
docker compose pull
docker compose up -d
```

The default image tag is `latest` (stable). Set `SILLYTAVERN_VERSION=staging`
only when you deliberately want the development build.

## Upstream references

- [Official Docker installation guide](https://docs.sillytavern.app/installation/docker/)
- [Official SillyTavern repository](https://github.com/SillyTavern/SillyTavern)
- [Configuration reference](https://docs.sillytavern.app/administration/config-yaml/)
