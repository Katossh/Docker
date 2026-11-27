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

Open **http://localhost:8081**. Create the first administrator account, then disable new-user registration in the Open WebUI admin settings.

## Model backend

Ollama integration is explicitly disabled.

The configured provider is an OpenAI-compatible API, defaulting to:

```text
http://host.docker.internal:1234/v1
```

Run llama.cpp on the Docker host with its OpenAI-compatible server enabled. Change `LLAMA_CPP_BASE_URL` in `.env` when the endpoint differs. If llama.cpp requires an API key, set `LLAMA_CPP_API_KEY` to that key.

To use another OpenAI-compatible provider, change the same URL and key. Providers can also be added in **Admin Panel → Settings → Connections**.

## Networking and persistence

- The host port is bound to `127.0.0.1` only; it is not exposed directly to the LAN or internet.
- The service joins the Docker network `ai-network`. Other containers attached to that network can reach it at `http://open-webui:8080`.
- User accounts, chats, settings, and uploads persist in the named volume `open-webui-data`.
- The local `.env` file is ignored by Git. Do not commit it.
