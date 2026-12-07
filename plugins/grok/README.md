# Automo Build plugin for Grok Build

```
grok plugin install Desygner/automo-build-mcp#plugins/grok --trust
```

Connects the Automo Build MCP server and adds two skills: `automo-build-operator` (build, test and ship with Automo Build's own agents) and `automo-build-host` (host the app you write here).

## What it contains

- `.mcp.json`: one remote MCP server, `automo-build`, at https://mcp.automo.build/mcp over Streamable HTTP.
- `skills/`: Markdown and one TypeScript client file for the app being built. Nothing runs at install: no hooks, no scripts, no local server.

## Network and credentials

- The only endpoint the plugin calls is https://mcp.automo.build (the MCP server and its OAuth sign-in).
- On first use Grok registers itself with the server and opens the browser, where the person signs in to Automo Build and approves the connection. There is no API key. Tokens are scoped, last one hour, and can be revoked from Automo Build's Integrations page.
- Every tool acts as the signed-in person, with their permissions, on the workspaces they belong to. Publishing to production happens only on their word.

Support: build@automo.ai. Privacy policy: https://automo.build/privacy-policy
