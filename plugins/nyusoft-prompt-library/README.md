# Nyusoft Prompt Library (plugin)

Connects Claude to the **Nyusoft shared AI prompt library** through the Nyusoft MCP server.

- **Transport:** remote Streamable HTTP (declared in [`.mcp.json`](.mcp.json)).
- **Auth:** OAuth 2.1 — Claude auto-registers and signs you in with Google (`@nyusoft.com` only).
  Nothing to paste; handled by the MCP server's authorization endpoints.
- **Tools provided:** `get_library_info`, `list_prompts`, `get_prompt`, `search_prompts`,
  `recommend_prompt`.

## Configure

Set the server URL in [`.mcp.json`](.mcp.json) to your deployed MCP server's public HTTPS address:

```json
{ "mcpServers": { "nyusoft-prompt-library": { "type": "http", "url": "https://mcp.your-domain.com/mcp" } } }
```

See the marketplace [README](../../README.md) for install instructions.
