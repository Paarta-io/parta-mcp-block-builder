# Parta Block Builder — MCP server

<img src="https://parta.io/wp-content/themes/parta/favicon.ico" alt="Parta" width="64" height="64" align="left" />

Compose custom Parta content blocks directly from your AI coding assistant. This is Parta's hosted **Block Builder** MCP server: describe a block as a tree of grids, flex containers, repeatables and panel elements, preview it, and save the result into a course section or as a reusable template — from any [MCP](https://modelcontextprotocol.io)-compatible client.

<br clear="left"/>

It's a single **remote** server — no local install, no dependencies. Point your client at the URL below and sign in when prompted.

| Field | Value |
| --- | --- |
| Name | `parta-block-builder` |
| Transport | Streamable HTTP (`http`) |
| URL | `https://mcp.parta.io/block-builder/v1` |
| Auth | OAuth (in-client sign-in on first use) |

## What it does

Once connected, your assistant can use the Parta Block Builder tools to:

- Compose custom blocks from a declarative description — grids, flex layouts, repeatables, panel elements
- Look up supported element types and their content formats
- Iterate on a block as a draft, then save it into a section or as a reusable template
- Share a preview link of a block before it goes into a course

The server works alongside [Parta Instructional Design](https://github.com/Paarta-io/parta-mcp-inst-design), which builds courses from ready-made templates.

## Connect

Pick your client. Everything reduces to one URL: `https://mcp.parta.io/block-builder/v1`. On first use the client opens an OAuth sign-in — complete it to authorize access.

### Claude Code

Install as a plugin (bundles the server, no config file needed):

```text
/plugin marketplace add Paarta-io/parta-mcp-block-builder
/plugin install mcp-block-builder@parta-io-block-builder
/reload-plugins
```

Or add the server directly from the CLI:

```bash
claude mcp add --transport http parta-block-builder https://mcp.parta.io/block-builder/v1
```

Then run `/mcp` and complete the OAuth flow when prompted.

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per project):

```json
{
  "mcpServers": {
    "parta-block-builder": {
      "url": "https://mcp.parta.io/block-builder/v1"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "parta-block-builder": {
      "type": "http",
      "url": "https://mcp.parta.io/block-builder/v1"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "parta-block-builder": {
      "serverUrl": "https://mcp.parta.io/block-builder/v1"
    }
  }
}
```

### Any other MCP client

Most clients accept a standard `mcpServers` block with an HTTP transport (Claude Desktop and others):

```json
{
  "mcpServers": {
    "parta-block-builder": {
      "type": "http",
      "url": "https://mcp.parta.io/block-builder/v1"
    }
  }
}
```

## MCP registry

This repository ships a [`server.json`](server.json) that follows the [official MCP registry](https://github.com/modelcontextprotocol/registry) schema, so the server can be published to the registry and discovered from any registry-aware client (including the [GitHub MCP Registry](https://github.com/mcp)).

Namespace: `io.parta/block-builder` (verified via the `parta.io` domain). Publishing is automated by the manual [`Publish to MCP Registry`](.github/workflows/publish-mcp.yml) GitHub Actions workflow — see [PUBLISHING.md](PUBLISHING.md) for setup and how to run it.

## Repository layout

```text
.
├── server.json                        # MCP registry manifest (universal — any MCP client)
├── .github/workflows/publish-mcp.yml  # manual workflow that publishes to the MCP registry
├── PUBLISHING.md                      # how to configure and run publishing
├── .claude-plugin/
│   ├── plugin.json                    # Claude Code plugin manifest (declares the remote server)
│   └── marketplace.json               # Claude Code marketplace catalog (enables /plugin marketplace add)
└── README.md
```

## Links

- Website: https://parta.io
- Support: support@parta.io
