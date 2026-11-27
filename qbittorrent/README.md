# qBittorrent + VueTorrent

Standalone qBittorrent stack using the official LinuxServer image and the official VueTorrent LinuxServer Docker Mod.

VueTorrent is a WebUI for qBittorrent, not a separate torrent engine. The mod installs the UI files into the container; you must enable the alternate WebUI once in qBittorrent settings.

## Start

From this directory:

```bash
cp .env.example .env
```

Edit `.env` and set `PUID` and `PGID` to the host account that should own downloaded files:

```bash
id
mkdir -p config downloads
docker compose pull
docker compose up -d
docker compose logs -f qbittorrent
```

With Podman Compose, replace `docker compose` with `podman compose`.

The first startup prints a temporary password for the `admin` account in the container logs. Retrieve it with:

```bash
docker compose logs qbittorrent | grep -i password
```

Sign in at **http://127.0.0.1:8082** (or your configured `QBITTORRENT_WEBUI_PORT`), then change the temporary password in qBittorrent's WebUI settings. If the password is not changed, LinuxServer generates a new temporary password on subsequent starts.

## Enable VueTorrent

The Docker Mod installs VueTorrent at `/vuetorrent`. In qBittorrent:

1. Open **Tools → Options → Web UI** (or **Settings → Web UI**, depending on the qBittorrent version).
2. Enable **Use alternative WebUI**.
3. Set **Files location** to `/vuetorrent`.
4. Save the settings and reload the page.

This is a one-time application setting stored in the persistent `config/` directory. The Compose file intentionally does not overwrite your qBittorrent preferences.

If the alternate UI does not load, inspect the container logs and confirm that the VueTorrent mod was installed and that the path is exactly `/vuetorrent`.

## Ports and exposure

- WebUI: `127.0.0.1:8082` on the host by default. It is not published to the LAN or the public Internet.
- BitTorrent: TCP and UDP `6881` by default, published on the host interfaces for incoming peer connections. Change `QBITTORRENT_TORRENTING_PORT` in `.env` to use another port.

If incoming peer connectivity matters, allow/forward the configured torrent port (both TCP and UDP) through your firewall/router. Do not expose the WebUI port publicly. For remote administration, use a VPN or an authenticated reverse proxy.

The WebUI port is deliberately the same inside and outside the container, as required by the LinuxServer image's `WEBUI_PORT` configuration.

## Persistence and updates

- `config/`: qBittorrent settings, credentials, and resume state.
- `downloads/`: downloaded and in-progress files.

Both directories and `.env` are ignored by Git. Back them up before making major changes. A normal shutdown does not remove them:

```bash
docker compose down
```

Update the images and recreate the container with:

```bash
docker compose pull
docker compose up -d
```

To use a fixed image or VueTorrent mod release instead of the current stable tags, change `QBITTORRENT_IMAGE` or `VUETORRENT_DOCKER_MOD` in `.env`.

## Upstream references

- [LinuxServer qBittorrent image](https://docs.linuxserver.io/images/docker-qbittorrent/)
- [VueTorrent installation guide](https://github.com/VueTorrent/VueTorrent/wiki/Installation)
- [VueTorrent LSIO Docker Mod package](https://github.com/VueTorrent/VueTorrent/pkgs/container/vuetorrent-lsio-mod)
