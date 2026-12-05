# Apex Plugin for Grok Build & Grok Bot

Official [Apex](https://apex.inc) plugin and hosted MCP connector for **Grok Build** (formerly Cursor), **Grok Bot**, and any MCP Streamable HTTP client.

Turn growth into a science directly from your editor or AI assistant: inspect revenue and attribution, wire tracking, create and graduate experiments, record and refine beliefs, compose communications and Adaptive Journeys, and manage Partner Network programs across all of your Apex workspaces.

> **What's in this repository:** the plugin setup, the agent skills, and this guide. It is the public home of the Apex MCP server and the place to [open an issue](https://github.com/apex-incorporated/apex-plugin/issues). The server itself runs hosted at `app.apex.inc/api/mcp` and ships compiled on npm as [`@apex-inc/mcp-server`](https://www.npmjs.com/package/@apex-inc/mcp-server); its source is not published here.

## One-Click Setup (OAuth 2.1)

This plugin connects to Apex's hosted Streamable HTTP MCP server at:

```text
https://app.apex.inc/api/mcp
```

No API keys or environment variables are required:

1. Install the **Apex** plugin from the Grok Build or Grok Bot marketplace (or add `https://app.apex.inc/api/mcp` as an HTTP MCP server).
2. Click **Sign in with Apex** when prompted.
3. Choose your permissions (**Read & Write** or **Read-only**) and whether to allow **All workspaces** or pin the connection to **One workspace**.
4. Start asking your agent about your workspaces — e.g. `"List my Apex workspaces"` or `"Show running experiments"`.

### Working Across Multiple Workspaces

One Apex connection covers every organization and workspace your account belongs to:

- Call `list_workspaces` to see all workspaces your account can access.
- Call `switch_workspace` to change the default workspace for subsequent tool calls.
- Pass `workspace_key` directly on any tool call to query or update a specific workspace without changing the active workspace (ideal for multi-workspace bots and concurrent tasks).
- If you pinned the connection to a single workspace during sign-in, Apex enforces that boundary on the server.

## Local Install (npm)

The same tools also run on your machine as [`@apex-inc/mcp-server`](https://www.npmjs.com/package/@apex-inc/mcp-server) (stdio). Add to `.cursor/mcp.json` or your MCP client's equivalent:

```json
{
  "mcpServers": {
    "apex": {
      "command": "npx",
      "args": ["-y", "-p", "@apex-inc/mcp-server@latest", "mcp-server"]
    }
  }
}
```

No key goes in the file. The first Apex tool call prints a link to approve the connection in your browser. For CI or a locked-down machine, set `APEX_API_KEY` instead (create one under **Settings → AI Agents**).

### Compact vs. Full Tool Lists

Apex has a large tool catalog. Clients that load every tool up front (Claude, VS Code Copilot, Windsurf, Codex) get **compact mode** automatically: about a dozen core tools plus `find_apex_tools`, `call_apex_read`, and `call_apex_write`, which reach the rest on demand. Editors that load tools lazily (Grok Build, Claude Code) get the full list. Override with `APEX_MCP_MODE=compact|full` or `--mode=...`, and narrow to some areas with `--groups=experiments,measurement` (or `?mode=compact&groups=...` on the hosted URL).

## Permissions & Scopes

| Scope | What it allows |
|---|---|
| `mcp:read` | Read workspaces, metrics, attribution, experiments, beliefs, communications, journeys, campaigns, partners, and setup status. |
| `mcp:write` | Create, edit, archive, and publish experiments, beliefs, communications, journeys, campaigns, links, and workspace settings. |

Every request runs under your own Apex organization role and permissions. Choosing **Read-only** during OAuth approval blocks all mutating actions on the server.

## OAuth 2.1 Discovery Endpoints

- Protected Resource Metadata (RFC 9728): `https://app.apex.inc/.well-known/oauth-protected-resource`
- Authorization Server Metadata (RFC 8414): `https://app.apex.inc/.well-known/oauth-authorization-server`
- Dynamic Client Registration (RFC 7591): `https://app.apex.inc/api/oauth/register`
- Authorization (PKCE S256 required): `https://app.apex.inc/oauth/authorize`
- Token Exchange & Rotating Refresh: `https://app.apex.inc/api/oauth/token`
- Token Revocation (RFC 7009): `https://app.apex.inc/api/oauth/revoke`

## Included Skills

This plugin ships Apex's ambient agent skills under `./skills/`, teaching your AI assistant how to wire tracking safely, check for live experiments before editing code, compose journeys and emails, and read attribution accurately.

## Support, Privacy & Legal

- Website: https://apex.inc
- Documentation: https://app.apex.inc/docs/mcp/installation
- Support: https://app.apex.inc/support · support@apex.inc
- Privacy Policy: https://apex.inc/legal/privacy
- Terms of Service: https://apex.inc/legal/terms
- License: MIT (`./LICENSE`)
