# Blender MCP

Standalone MCP server for Blender using `supercorp/supergateway:uvx` and Streamable HTTP transport (`mcp-for-blender`).

## Prerequisites

1. Install `addon.py` from [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) in Blender (**Edit → Preferences → Add-ons**).
2. Open the 3D Viewport sidebar (`N` → **MCP for Blender** / **BlenderMCP**) and click **Connect to MCP server** so Blender listens on `127.0.0.1:9876`.

## Start

From this directory:

```bash
cp .env.example .env
docker compose pull
docker compose up -d
docker compose logs -f blender-mcp
```

With Podman Compose, replace `docker compose` with `podman compose`.

## MCP endpoint

- From the host (including containers using `network_mode: "host"`): `http://127.0.0.1:3002/mcp`

Configure the client (such as Open WebUI **Admin Panel → Settings → External Tools**) to use **MCP (Streamable HTTP)** with **Auth: None**.

## Configuration and networking

- Uses `network_mode: "host"` so the container connects directly to Blender's loopback socket (`127.0.0.1:9876`) without `pasta` or bridge NAT workarounds.
- `supergateway` is bound explicitly with `--host 127.0.0.1` so port `3002` is reachable on host loopback only.
- `BLENDER_MCP_PORT`: host loopback HTTP port, default `3002`.
- `BLENDER_HOST` / `BLENDER_PORT`: Blender addon socket target, default `127.0.0.1:9876`.
- `BLENDER_MCP_PACKAGE`: PyPI package run by `uvx`, default `mcp-for-blender`.
- The local `.env` file is ignored by Git. Do not commit it.
