# DCC-MCP NASA 3D Assets

<p align="center">
  <img src="docs/assets/dcc-asset-nasa3d.svg" alt="DCC-MCP · NASA3D-ASSETS" width="600">
</p>

## Agent workflow

AI agents can use `dccmcp` for discovery and calls; the default local
profile may call an instance directly, while gateway routing is available.
IDE users may use the MCP endpoint. Prefer typed skills and tools over raw scripts.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents.
The `dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is
missing, even when an older `dcc-mcp-cli` exists, ask the user before
installing the latest official release:

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI. In CLI v0.23.3, a later
eligible command such as `dccmcp list` may apply it at startup. `--version`,
`--help`, `update inspect`, `update discover`, and `doctor` leave it staged;
not every read-only command has that behavior. Skipping update maintenance prevents
automatic application. This does not update a running `dcc-mcp-server`; update
that server in its own environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the returned next_step before calling the selected tool.
dccmcp call <tool-slug> --json '{"key":"value"}'
```

`dcc-types` reports release-catalog support; `list` reports live sessions. If a
search returns a `next_step`, follow it to load a skill, describe the tool, or call it as directed. For post-task improvement,
route task calls with `--require-gateway --agent-session-id <task-id>`, then
query `dccmcp stats --range 24h --session-id <task-id>`. Direct local MCP
calls are not included in gateway statistics. Pass the bounded evidence to
the `review_skill_improvement` prompt from `dcc-mcp-skills-creator`.


![Workflow showcase](docs/images/dcc-asset-nasa3d-showcase.webp)

Search and download files from the public
[NASA-3D-Resources](https://github.com/nasa/NASA-3D-Resources) repository.
Search uses GitHub's recursive tree without checking its truncation flag, so
results may be incomplete. The requested `limit` can also restrict matches.

## Install

Runtime execution requires `dcc-mcp-core` 0.22.2 or newer. Python 3.7
compatibility is retained through the organization's 2026-12-31 support
deadline; use a Python 3.7-compatible core release when running on Python 3.7.

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-nasa3d
dccmcp marketplace install dcc-asset-nasa3d
```

## License And Usage

NASA's 3D Resources repository says the assets are "free and without
copyright", but NASA insignia, identifiers, and related imagery have separate
brand/media usage rules. Do not imply NASA endorsement and check the official
NASA Images and Media Guidelines before product, advertising, or logo use.

This skill returns `license_name`, `license_url`, and a validated `asset_descriptor` in download
results. The descriptor carries the local path, source URL, and usage attribution for a DCC
adapter import skill.

## Tools

- `search_nasa3d_assets`
- `download_nasa3d_file`

Downloads use the source file's basename in the selected output directory and
overwrite an existing file with that name. Use a new directory or back up the
existing file before downloading. The current tool annotation does not reflect
this overwrite behavior.
