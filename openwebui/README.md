# Open WebUI

Standalone Open WebUI service for the Docker stack.

## Start

From this directory:

```bash
cp .env.example .env
openssl rand -hex 32
```

Put the generated value into `WEBUI_SECRET_KEY` in `.env`, then run:

```bash
docker compose up -d
docker compose logs -f open-webui
```

Open **http://127.0.0.1:8081** by default. Create the first administrator account, then disable new-user registration in the Open WebUI admin settings.

## Model backend

Ollama integration is explicitly disabled.

The configured provider is an OpenAI-compatible API, defaulting to:

```text
http://127.0.0.1:1234/v1
```

Run llama.cpp on the host with its OpenAI-compatible server enabled. Change `LLAMA_CPP_BASE_URL` in `.env` when the endpoint differs. Set `LLAMA_CPP_API_KEY` when the server requires an API key.

## Blender MCP

The Blender MCP service in `../blender` exposes a Streamable HTTP endpoint on host loopback. Start it separately and make sure the Blender add-on is running.

In Open WebUI, open **Admin Settings → Integrations → External Tool Servers**, add a connection with type **MCP (Streamable HTTP)**, and use:

```text
http://127.0.0.1:3002/mcp
```

Select **Auth: None**. The endpoint is loopback-only and is intended for this local host-network setup.

## Networking and persistence

- Open WebUI uses `network_mode: "host"` so its backend can reach host-loopback services such as llama.cpp and Blender MCP.
- Blender MCP also uses host networking. Both services therefore address each other and host services through `127.0.0.1`; no bridge network or `host.docker.internal` alias is needed.
- Open WebUI binds to `127.0.0.1` on `OPEN_WEBUI_PORT` (default `8081`). It is not exposed directly to the LAN.
- Host networking uses the host's ports directly; there is no Compose `ports` mapping.
- User accounts, chats, settings, and uploads persist in the named volume `open-webui-data`.
- The local `.env` file is ignored by Git. Do not commit it.
