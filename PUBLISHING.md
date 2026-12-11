# Publishing & directory checklist

Operational playbook for publishing and refreshing Retro Diffusion MCP across every major MCP directory and client marketplace.

## 1. Official MCP Registry (auto-propagates to GitHub MCP Registry, VS Code & PulseMCP)

`server.json` is bumped to `1.3.0` with OAuth 2.1 + optional Bearer API key support.

Install `mcp-publisher` from https://github.com/modelcontextprotocol/registry/releases/latest (or `brew install mcp-publisher`), then run from this repo root:

```bash
mcp-publisher login dns --domain retrodiffusion.ai --private-key "<hex-ed25519-key>"
mcp-publisher publish
```

Verify live:
```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.retrodiffusion"
```

## 2. High-impact client & directory submissions

| Surface | URL | Auth Supported | Notes |
|---|---|---|---|
| **Anthropic Claude Connectors** | https://claude.ai/settings/connectors (and Anthropic Partner Directory form) | OAuth 2.1 (RFC 9728 + DCR + PKCE S256) | Now fully eligible with live OAuth 2.1 |
| **OpenAI ChatGPT Connectors** | https://platform.openai.com/apps (or ChatGPT Connector submission) | OAuth 2.1 (RFC 9728 + DCR + PKCE S256) | Now fully eligible with live OAuth 2.1 |
| **Claude Plugin Directory** | https://platform.claude.com/plugins/submit | OAuth 2.1 | Manifest at `.claude-plugin/marketplace.json` |
| **Cursor Marketplace** | https://cursor.com/marketplace/publish | OAuth 2.1 | Manifest at `.cursor-plugin/plugin.json` + logo |
| **Smithery** | https://smithery.ai/new | OAuth 2.1 | Paste `https://mcp.retrodiffusion.ai/mcp` |
| **Glama** | https://glama.ai/mcp/connectors & https://glama.ai/mcp/servers | OAuth 2.1 | `glama.json` already claims ownership |
| **PulseMCP** | https://www.pulsemcp.com/submit | OAuth 2.1 | Also auto-ingests Official MCP Registry |
| **Cline MCP Marketplace** | https://github.com/cline/mcp-marketplace | OAuth 2.1 / Bearer | Submit via repo PR / issue |
| **mcp.so / mcpmarket.com / mcpservers.org** | https://mcp.so · https://mcpmarket.com/submit · https://mcpservers.org/submit | OAuth 2.1 | Paste repo URL + endpoint |

## 3. Copy-paste submission kit

- **Name:** `Retro Diffusion` (or `Retro Diffusion Pixel Art & Low-Poly 3D`)
- **Tagline:** `Real pixel art, sprite animations, tilesets, Retro Craft assets, and rigged Low-Poly 3D models in your AI assistant.`
- **Description:** `Hosted MCP server for Retro Diffusion (41 typed tools, OAuth 2.1). Generate authentic grid-aligned pixel art sprites, character animations, seamless tilesets, Retro Craft assets, and rigged Low-Poly 3D models (.glb, .bbmodel, Minecraft) directly from Claude, ChatGPT, Cursor, VS Code, or any MCP client. Includes 100+ styles, free cost estimation, free deterministic pixel QA, pay-per-generation balance that never expires, and optional monthly Usage Plans.`
- **Endpoint:** `https://mcp.retrodiffusion.ai/mcp` (Streamable HTTP)
- **Authentication:** `OAuth 2.1` (RFC 9728 + RFC 8414 + RFC 7591 Dynamic Client Registration + PKCE S256) — plus optional `Authorization: Bearer <rdpk-key>`
- **OAuth Protected Resource Metadata:** `https://mcp.retrodiffusion.ai/.well-known/oauth-protected-resource`
- **OAuth Authorization Server Metadata:** `https://api.retrodiffusion.ai/.well-known/oauth-authorization-server`
- **Repository:** `https://github.com/Retro-Diffusion/retro-diffusion-mcp`
- **Website / MCP Page:** `https://retrodiffusion.ai/mcp`
- **API Documentation:** `https://retrodiffusion.ai/app/guide/api`
- **Logo URL:** `https://raw.githubusercontent.com/Retro-Diffusion/retro-diffusion-mcp/master/assets/logo.png`
- **Categories:** `Image Generation`, `Game Development`, `3D Modeling`, `Creative Tools`
- **Tool Count:** `41`
- **Support:** `support@retrodiffusion.com` · `https://discord.gg/retrodiffusion`
- **Privacy Policy:** `https://retrodiffusion.ai/privacy` · **Terms:** `https://retrodiffusion.ai/terms`
