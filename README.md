# Parta Block Builder — MCP server

<img src="https://parta.io/wp-content/themes/parta/favicon.ico" alt="Parta" width="64" height="64" align="left" />

Compose custom Parta content blocks with your AI assistant. This is Parta's hosted **Block Builder** MCP server: describe a block as a tree of grids, flex containers, repeatables and panel elements, preview it, and save the result into a course section, in place of an existing block, or as a reusable template — from Claude or any other [MCP](https://modelcontextprotocol.io)-compatible client.

<br clear="left"/>

It's a single **remote** server — no local install, no dependencies. Point your client at the URL below and sign in with your Parta account when prompted.

| Field | Value |
| --- | --- |
| Name | `parta-block-builder` |
| Transport | Streamable HTTP (`http`) |
| URL | `https://mcp.parta.io/block-builder/v1` |
| Auth | OAuth — sign in with your Parta account on first use |

## Requirements

- A [Parta](https://parta.io) account.
- MCP access enabled for your company in Parta. If sign-in succeeds but the tools answer
  *"MCP Block Builder is not enabled for this company"*, contact support@parta.io.

## What it does

Once connected, your assistant can use the Parta Block Builder tools to:

- Compose custom blocks from a declarative description — grids, flex layouts, repeatables, panel elements
- Look up supported element types and their content formats
- Read the structure of existing blocks in the same format, to rework or restyle them
- Iterate on a block as a draft, then save it as a new block in a section, in place of an existing block, or as a reusable template
- Preview a block before it goes into a course — inline in the chat in clients that support MCP Apps, or through a shareable preview link

The server works alongside [Parta Instructional Design](https://github.com/Paarta-io/parta-mcp-inst-design), which builds courses from ready-made templates.

## Connect

Pick your client. Everything reduces to one URL: `https://mcp.parta.io/block-builder/v1`. On first use the client opens an OAuth sign-in — complete it with your Parta account to authorize access.

### Claude (web, desktop, and mobile apps)

1. Open the **Connectors** settings — [claude.ai/customize/connectors](https://claude.ai/customize/connectors) — and add a **custom connector**.
2. Name it `Parta Block Builder` and paste the URL `https://mcp.parta.io/block-builder/v1`.
3. Click **Connect** and sign in with your Parta account.

On Team and Enterprise plans, an organization owner may need to add the connector for the organization first.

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

Most other clients accept a standard `mcpServers` block with an HTTP transport:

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
│   ├── icon.png                       # icon for the plugin directory and the MCP registry (1024×1024)
│   ├── plugin.json                    # Claude Code plugin manifest (declares the remote server)
│   └── marketplace.json               # Claude Code marketplace catalog (enables /plugin marketplace add)
└── README.md
```

## Links

- Parta MCP: https://parta.io/mcp/
- Privacy policy: https://parta.s3.us-east-1.amazonaws.com/Parta.io+Privacy+Policy.pdf
- Support: support@parta.io
