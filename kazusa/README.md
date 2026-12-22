# Kazusa — rootless Podman

This directory builds and runs [Kazusa](https://github.com/f1yingbanana/kazusa)
using the container startup path maintained by the upstream project. The image
is built locally from the pinned upstream commit in `.env.example`.

The service is intended for **rootless Podman** and does not use privileged
mode, host networking, host PID/IPC namespaces, or broad host-directory mounts.
The app runs as container UID 0 inside Podman's unprivileged user namespace;
that UID maps to the invoking host user, not host root.

## Requirements

- Rootless Podman with the `pasta` networking backend.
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

The web UI is bound to host loopback only. Do not change
`KAZUSA_BIND_ADDRESS` to `0.0.0.0` unless you have deliberately put an
authenticated HTTPS reverse proxy in front of it. The owner sign-in token is
sensitive.

## Connect to a local llama.cpp server

The default `pasta` network does not let the container access services bound
to the host's loopback interface. This is intentional.

To let Kazusa reach a host-local OpenAI-compatible server (for example,
llama.cpp on `127.0.0.1:1234`), edit `.env`:

```dotenv
KAZUSA_NETWORK_MODE=pasta:--map-gw
```

Then recreate the service:

```bash
podman compose up -d
```

In Kazusa's model settings, use this base URL:

```text
http://host.containers.internal:1234/v1
```

This network option deliberately allows the container to reach host loopback
services. It therefore exposes more than just the model API to the container;
leave the default `pasta` mode enabled unless this access is needed. No
`network_mode: host` is used.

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
