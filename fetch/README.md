# Fetch MCP

Standalone web-page fetching MCP server using the official `mcp/fetch` image and Streamable HTTP transport.

## Start

This service joins the shared Docker network `ai-network`, which is created by the Open WebUI Compose stack. Start that stack first.

From this directory:

```bash
cp .env.example .env
docker compose pull
docker compose up -d
docker compose logs -f fetch-mcp
```

## MCP endpoints

- From another container attached to `ai-network`: `http://fetch-mcp:3001/mcp`
- From the Docker host: `http://127.0.0.1:3001/mcp`

Configure the client to use **Streamable HTTP**. No authentication is configured; the host port is therefore bound to loopback only. Containers on the shared Docker network can reach the service directly.

## Configuration

- `FETCH_MCP_PORT`: host-side port, default `3001`.
- `HOST=0.0.0.0`: listen on the container network interface.
- `PORT=3001`: HTTP server port inside the container.
- `FETCH_TIMEOUT_MS=60000`: default page-fetch timeout.

The service preserves the Fetch server's default security checks. In particular, it does not enable `--allow-private-ips`; requests to loopback, private, link-local and other non-public addresses remain blocked.

## What it does

Fetch retrieves a URL and extracts page content as Markdown. It is not a search engine; use SearXNG for web search and Fetch to read selected pages.

Official documentation: https://github.com/modelcontextprotocol/servers/tree/main/src/fetch
