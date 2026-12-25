# REA — rootless Podman

This stack runs [REA (Reverse Engineer Anything)](https://github.com/morluto/rea) through the maintained [REA container image](https://github.com/ebirn/rea-container).

The image is pinned to `ghcr.io/ebirn/rea-container:v0.3.0` (REA 7.0.0). It includes Ghidra, JADX, Rizin, Binwalk, unblob and other static-analysis tools. The image is pulled from GHCR; this repository does not duplicate or fork the upstream toolchain.

## Isolation

The container runs rootless under Podman and keeps the image's unprivileged `node` user. It has:

- no network (`network_mode: none`);
- no Linux capabilities and `no-new-privileges`;
- a read-only container filesystem;
- a read-only `samples/` mount and a separate writable `out/` mount;
- temporary writable `/tmp` and `/home/node` tmpfs mounts.

No ports are exposed. REA is a command-line tool and stdio MCP server, not an HTTP service; do not start it with `podman compose up -d`.

## Setup

From this directory:

```bash
cp .env.example .env
podman compose pull rea
```

Put binaries, firmware images, APKs or other inputs in `samples/`. REA sees them at `/samples` and cannot modify them. Results should be written under `/out`, which maps to this directory's `out/`.

## Run REA commands

Check the installed toolchain:

```bash
podman compose run --rm -T rea doctor
```

Show the CLI help:

```bash
podman compose run --rm -T rea --help
```

Example Ghidra decompilation:

```bash
podman compose run --rm -T rea decompile /samples/example.bin entry --provider ghidra
```

Use the command's help to see its available options and specify output paths under `/out`.

## Use as an MCP server

REA speaks MCP over standard input/output. Launch it on demand from an MCP client with this command (use an absolute path to this repository's `rea/compose.yaml` in the client configuration):

```bash
podman compose -f /absolute/path/to/Docker/rea/compose.yaml run --rm -T rea mcp
```

The `-T` flag disables pseudo-TTY allocation; MCP needs a clean stdio stream. Keep the project's `samples/` and `out/` directories available to the process.

## Optional settings

Edit `.env` to enable features:

```dotenv
# Persist Ghidra analysis checkpoints between MCP sessions:
REA_GHIDRA_CHECKPOINT_DIR=/out/ghidra-checkpoints

# Optionally limit the tool catalogue:
# REA_MCP_TOOL_FAMILIES=native,artifact,firmware,android,session
# REA_MCP_TOOL_CATALOG_PROFILE=hot-cold

# Stop an idle MCP server after this interval:
# REA_IDLE_TIMEOUT=2h
```

Ghidra checkpoints consume disk space. Removing them also removes the saved analysis state. See the [upstream container README](https://github.com/ebirn/rea-container#optional-settings) for the full list and semantics of these settings.

## Update

The image is pinned for reproducible rebuilds. To move to a newer upstream release, change `REA_IMAGE` in `.env` (and `compose.yaml`'s fallback tag) to the desired tag, then run:

```bash
podman compose pull rea
podman compose run --rm -T rea doctor
```

## Limitations

This setup is intended for static analysis in an offline container. It does not provide dynamic process capture or commercial GUI integrations such as IDA, Hopper or JEB. REA itself is not the security boundary; the Podman restrictions above are.
