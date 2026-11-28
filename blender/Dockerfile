FROM python:3.12-slim AS build

RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN python -m pip install --no-cache-dir uv \
    && uv venv /opt/venv \
    && uv pip install --python /opt/venv/bin/python \
       "git+https://projects.blender.org/lab/blender_mcp.git#subdirectory=mcp"

FROM python:3.12-slim

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY --from=build /opt/venv /opt/venv

EXPOSE 3002

ENTRYPOINT ["blender-mcp"]
CMD ["--transport", "http", "--host", "127.0.0.1", "--port", "3002"]
