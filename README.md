# FamilyWhole Catalogue MCP Server

Search game-ready rigged 3D heroes (GLB+FBX for Unity, Unreal and Blender), environments, VFX, soundtracks, fonts and comics from [FamilyWhole](https://familywhole.com) by Aurora Ember Cyber Bio Lab — directly from your AI assistant.

**Endpoint:** `https://mcp.familywhole.com/` — Streamable HTTP, read-only, no authentication required.

## Tools

| Tool | Description |
|---|---|
| `search_catalogue(query, category, limit)` | Search the shop by keyword and/or category; returns titles, licence prices in EUR, images and shop URLs |
| `get_product(handle)` | Product details: description, licence prices, category, image, shop URL |
| `list_categories()` | All catalogue categories |
| `list_free_samples()` | Free postcards, free font and free sound+shader pages |

Read-only: no generation, no purchases, no writes. Purchases happen in the shop at familywhole.com.

## Connect

### Claude Code
```bash
claude mcp add --transport http familywhole https://mcp.familywhole.com/
```

### Cursor / VS Code (`.muse/mcp.json` or `.vscode/mcp.json`)
```json
{
  "mcpServers": {
    "familywhole": {
      "type": "http",
      "url": "https://mcp.familywhole.com/"
    }
  }
}
```

### Claude Desktop / other MCP clients
Add a remote (Streamable HTTP) server with URL `https://mcp.familywhole.com/`.

Then ask, for example: *"Find a rigged Viking hero for Unity under €100"* or *"What free samples does FamilyWhole offer?"*

## Licence

Catalogue data, product names and images belong to FamilyWhole / Aurora Ember Cyber Bio Lab; buying a product grants the licence stated in the shop. The server description and `server.json` in this repository are MIT-licensed.

## Links

- Shop: https://familywhole.com
- Comics and worlds: https://infiniteheroes.app
- MCP endpoint: https://mcp.familywhole.com/
