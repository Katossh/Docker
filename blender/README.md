# Blender MCP

Runs the official MCP server from [Blender's `lab/blender_mcp` project](https://projects.blender.org/lab/blender_mcp) and connects it to Blender's official bridge add-on. The service uses a small image derived from `supercorp/supergateway:uvx`; the derived image adds Git and CA certificates because `uvx` installs the official server from a Git URL. Supergateway itself is not used.

## Prerequisites

1. Install and enable Blender's official **MCP** extension (`bl_ext.lab_blender_org.mcp`).
2. Make sure its bridge server is running. The default socket is `127.0.0.1:9876`.
3. Keep the extension and the MCP server from the same `lab/blender_mcp` project. This service is not compatible with the separate `mcp-for-blender` add-on from `ahujasid/mcp-for-blender`.

## Start

From this directory:

```bash
cp .env.example .env
podman compose up -d --build
podman compose logs -f blender-mcp
```

With Docker Compose, replace `podman compose` with `docker compose`.

The first start builds the local `localhost/blender-mcp:uvx` image and installs Git and CA certificates. At runtime, `uvx` fetches and installs the official Python MCP package from the project's `mcp/` subdirectory. This requires outbound access to projects.blender.org and the Python package index.

**Important:** `up --force-recreate` recreates the container but does not rebuild its image. After changing the Dockerfile, rebuild explicitly:

```bash
podman compose build --no-cache blender-mcp
podman compose up -d --force-recreate blender-mcp
```

Verify that Git is available inside the running container:

```bash
podman compose exec blender-mcp sh -lc 'command -v git && git --version && uvx --version'
```

## Connect Open WebUI

The Open WebUI service in `../openwebui` also uses `network_mode: "host"`. In **Admin Settings → Integrations → External Tool Servers**, add an **MCP (Streamable HTTP)** connection with:

- **URL:** `http://127.0.0.1:3002/`
- **Auth:** None

The official adapter serves Streamable HTTP at the root path (`/`), not `/mcp`.

## Configuration and networking

- Both services use host networking so the adapter can reach Blender at `127.0.0.1:9876`, and Open WebUI can reach the adapter at `127.0.0.1:3002`.
- The HTTP server binds to `127.0.0.1` only. It is not exposed to the LAN.
- `BLENDER_ADDON_HOST`: Blender add-on socket address, default `127.0.0.1`. Compose passes this to the adapter as `BLENDER_MCP_HOST`.
- `BLENDER_ADDON_PORT`: Blender add-on socket port, default `9876`. Compose passes this to the adapter as `BLENDER_MCP_PORT`.
- `BLENDER_MCP_HTTP_PORT`: host-loopback HTTP port for Open WebUI, default `3002`.
- The separate Compose variable names prevent old `.env` files from reusing the former `BLENDER_MCP_PORT=3002` HTTP setting as the Blender TCP port.
- The local `.env` file is ignored by Git. Do not commit it.
