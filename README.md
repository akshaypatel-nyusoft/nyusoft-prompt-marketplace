# Nyusoft Plugin Marketplace

A Claude Code / Claude apps **plugin marketplace** that distributes the **Nyusoft Prompt Library**
as a one-click connector. Installing the plugin registers the Nyusoft MCP server and signs you in
with Google (`@nyusoft.com` only) — no manual URL or token entry.

```
marketplace/
├── .claude-plugin/
│   └── marketplace.json            # the catalog (lists the plugin)
└── plugins/
    └── nyusoft-prompt-library/
        ├── .claude-plugin/
        │   └── plugin.json         # plugin manifest
        ├── .mcp.json               # declares the remote HTTP MCP server
        └── README.md
```

## 1. Set your MCP server URL (one-time)

Edit [`plugins/nyusoft-prompt-library/.mcp.json`](plugins/nyusoft-prompt-library/.mcp.json) and replace
the placeholder with your **public HTTPS** MCP URL (the deployed `mcp-server`, see `DEPLOYMENT.md`):

```json
{
  "mcpServers": {
    "nyusoft-prompt-library": {
      "type": "http",
      "url": "https://mcp.your-domain.com/mcp"
    }
  }
}
```

> The URL must be reachable over public HTTPS. An ngrok tunnel works for testing, but use a stable
> production URL before sharing the marketplace with the team.

## 2. Publish it (so others can add it)

`source: "./plugins/..."` resolves relative to the **repository root**, so this folder must be the
root of its own Git repo. Push it to GitHub:

```bash
cd marketplace
git init && git add . && git commit -m "Nyusoft prompt library marketplace"
git remote add origin git@github.com:nyusoft/nyusoft-prompt-marketplace.git
git push -u origin main
```

## 3. How teammates add & install it

**In Claude Code (CLI):**

```shell
/plugin marketplace add nyusoft/nyusoft-prompt-marketplace
/plugin install nyusoft-prompt-library@nyusoft-prompts
```

**In the Claude apps (web/desktop):** Customize → **Connectors** → **Add marketplace** →
enter `nyusoft/nyusoft-prompt-marketplace` (the `owner/repo`) → **Sync**, then **Browse plugins**
and install **Nyusoft Prompt Library**.

On first use Claude opens Google sign-in; after you authenticate with your `@nyusoft.com` account the
prompt tools (`get_library_info`, `list_prompts`, `get_prompt`, `search_prompts`, `recommend_prompt`)
become available.

## Updating

Bump `version` in the plugin manifest (and/or marketplace entry) and push. Users refresh with
`/plugin marketplace update nyusoft-prompts`.
