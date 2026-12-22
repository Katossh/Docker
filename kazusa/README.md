# Kazusa — rootless Podman

This directory builds and runs [Kazusa](https://github.com/f1yingbanana/kazusa)
using the container startup path maintained by the upstream project. The image
is built locally from the pinned upstream commit in `.env.example`.

The service uses **rootless Podman with host networking**. The container still
runs in Podman's unprivileged user namespace; it is not a privileged container
and does not run as host root. It does not request extra Linux capabilities or
mount broad host directories.

## Requirements

- Rootless Podman.
- A Compose provider available through `podman compose` (for example,
  `podman-compose`).
- Internet access during the image build and the first world setup.

## Build and start

From this directory:

```bash
cp .env.example .env
podman compose build
podman compose up -d
podman compose logs -f kazusa
```

Open **http://127.0.0.1:3000**. The first run opens Kazusa's setup guide:
choose/download a world, select the active characters and your role, then
configure a model provider.

### Host networking implications

Host networking removes network namespace isolation and shares the host's
network stack. There is no `ports:` mapping in this mode; Kazusa listens on
host port `3000` directly. Upstream container mode binds the frontend to
`0.0.0.0`, so it may be reachable from other machines on your LAN depending
on your firewall. Restrict access with your host firewall; do not expose port
3000 to the public Internet without an authenticated HTTPS reverse proxy.

## Local llama.cpp backend

Host networking allows Kazusa to access services bound to the host loopback.
For a llama.cpp server listening on `127.0.0.1:1234`, configure Kazusa's
OpenAI-compatible provider with:

```text
http://127.0.0.1:1234/v1
```

Use the API key configured in llama.cpp, or the placeholder expected by your
server when authentication is disabled.

## Owner sign-in

Kazusa stores its Gateway token in the persistent world volume. After the
initial setup, retrieve it locally:

```bash
podman exec kazusa sh -lc \
  "sed -n 's/^OPENCLAW_GATEWAY_TOKEN=//p' /app/apps/kazusa/world/.state/.env"
```

Use the token in the owner sign-in flow. Treat it like a password; do not
paste the token into chat, commit it, or expose it in a public URL.

## Persistence

The following named volumes survive container recreation:

- `kazusa-world`: the active world, Gateway credentials, chat, and saves.
- `kazusa-library`: downloaded world library.
- `kazusa-old-worlds`: worlds set aside by newer Kazusa versions.

`podman compose down` preserves these volumes. **Do not use
`podman compose down -v`** unless you intend to delete all Kazusa data.

## Update Kazusa

The build is pinned to a verified upstream commit so rebuilding is repeatable.
To build from the latest upstream `main` instead:

```bash
KAZUSA_REF=main podman compose build --no-cache
podman compose up -d
```

Your world volumes remain mounted. Kazusa's in-app updater is disabled in
container mode; update the image instead. The world itself can still receive
updates from its creator in the application.

To return to a fixed revision, set `KAZUSA_REF` in `.env` to a branch, tag,
or commit SHA, then rebuild.

## Logs and troubleshooting

```bash
podman compose ps
podman compose logs -f kazusa
podman compose restart kazusa
```

A clean stop may take several minutes because Kazusa waits for active turns to
finish and autosaves the world; the Compose stop grace period is five minutes.
