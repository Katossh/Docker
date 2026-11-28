# Blender MCP

Standalone MCP server for Blender using `supercorp/supergateway:uvx` and Streamable HTTP transport (`mcp-for-blender`).

## Prerequisites

1. Install the Blender add-on from the official package:

   ```bash
   uvx mcp-for-blender install-addon
   ```

2. Enable **Interface: MCP for Blender** in Blender preferences if it is not already enabled.
3. In the 3D Viewport sidebar (`N` → **MCP for Blender**), start the MCP server if it is not already running. The add-on should listen on `127.0.0.1:9876`.

## Start

From this directory:

```bash
cp .env.example .env
docker compose pull
docker compose up -d
docker compose logs -f blender-mcp
```

With Podman Compose, replace `docker compose` with `podman compose`.

## Connect Open WebUI

The Open WebUI service in `../openwebui` also uses `network_mode: "host"`. In **Admin Settings → Integrations → External Tool Servers**, add an **MCP (Streamable HTTP)** connection with:

- **URL:** `http://127.0.0.1:3002/mcp`
- **Auth:** None

The connection is made by the Open WebUI backend. Because both containers share the host network namespace, the host-loopback URL reaches Supergateway directly.

## Configuration and networking

- Uses `network_mode: "host"` so the container connects directly to Blender's loopback socket (`127.0.0.1:9876`) without `pasta` or bridge NAT workarounds.
- Supergateway listens on `127.0.0.1` only. The MCP endpoint is not exposed to the LAN.
- Open WebUI must also use host networking to access `http://127.0.0.1:3002/mcp`. The Compose file in `../openwebui` is configured accordingly.
- `BLENDER_MCP_PORT`: host loopback HTTP port, default `3002`.
- `BLENDER_HOST` / `BLENDER_PORT`: Blender add-on socket target, default `127.0.0.1:9876`.
- `BLENDER_MCP_PACKAGE`: PyPI package run by `uvx`, default `mcp-for-blender`.
- The local `.env` file is ignored by Git. Do not commit it.
