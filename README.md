# Automo Build MCP server

[Automo Build](https://automo.build) gives your AI tool somewhere to send the work. Hand a feature to a cloud builder and it runs in parallel, off your machine, while you keep going. Every app comes with its own database, backend and hosting, so it is live in production with nothing to set up. This server lets your AI tool operate it as you: create projects, hand off builds, ask the CTO, Doctor, Security and QA agents, and publish.

It is free to start: a trial, then a USD 0 Free plan with a monthly credit allowance, a built-in database and web publishing.

## Two ways to use it

- **Automo builds it.** Describe the app; Automo Build's agents write, test and ship it.
- **You build it, Automo runs it.** Your own agent writes the code and pushes it with git. Automo Build gives it a live preview on every push, a backend (database with access rules, sign-in, files, server functions) and a public address. The `automo-build-host` skill, or the `automo_get_hosting_kit` tool, tells the agent what to build before it writes the first file.

## Connect

The server is remote, so there is nothing to install or run. It speaks Streamable HTTP at:

```
https://mcp.automo.build/mcp
```

Sign-in is OAuth in the browser on first use. There is no API key and no client registration; tokens are scoped and revocable.

| Client | How |
|---|---|
| Claude Code | `/plugin marketplace add Desygner/automo-build-mcp` then `/plugin install automo-build` |
| Claude.ai | Settings, Connectors, Add custom connector, `https://mcp.automo.build/mcp` |
| Cursor | Install the Automo Build plugin, or `npx automo-build connect cursor` |
| Codex | `npx automo-build connect codex` |
| Grok Build | `grok plugin install Desygner/automo-build-mcp#plugins/grok --trust`, or `npx automo-build connect grok` |
| Cline | Add the server below to `cline_mcp_settings.json` |
| Any MCP client | Add `https://mcp.automo.build/mcp` as a remote Streamable HTTP server |

```json
{
  "mcpServers": {
    "automo-build": {
      "type": "streamableHttp",
      "url": "https://mcp.automo.build/mcp"
    }
  }
}
```

Narrower catalogs live at `/mcp/core` (the core operator set) and `/mcp/observe` (read-only). Append `/builders` to route build instructions through builder subagents.

## Links

- Developer portal: https://automo.build/developers
- For agents: [AGENTS.md](AGENTS.md) and https://automo.build/llms.txt
- Agent registration: https://automo.build/auth.md
- OpenAPI: https://mcp.automo.build/openapi.json
- Server card: https://mcp.automo.build/.well-known/mcp-server-card.json
- Privacy policy: https://automo.build/privacy-policy
- Support: build@automo.ai

## What is in this repository

- `server.json`: the official MCP Registry entry.
- `plugins/claude-code`: the Claude plugin (Claude Code and Cowork), with the operator skill, first-run setup and `/automo-handoff`.
- `plugins/cursor`: the Cursor plugin, with the same server and skill.
- `plugins/openai`: the ChatGPT and Codex plugin.
- `plugins/grok`: the Grok Build plugin, listed in this repository's own Grok marketplace (`.grok-plugin/marketplace.json`).
- `npm-cli`: `npx automo-build connect`.

Everything here is generated from the Automo Build runtime; edits made directly in this repository are overwritten.
