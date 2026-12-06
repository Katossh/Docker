FROM docker.io/supercorp/supergateway:uvx

# uvx resolves the official Blender MCP dependency from a Git repository.
# The upstream uvx image does not include Git.
USER root
RUN apk add --no-cache git ca-certificates
