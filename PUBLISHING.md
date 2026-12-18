# Publishing & directory checklist

Operational playbook for publishing and refreshing Retro Diffusion MCP across every major MCP directory and client marketplace.

## 1. Official MCP Registry (auto-propagates to GitHub MCP Registry, VS Code & PulseMCP)

`server.json` is bumped to `2.0.0` with all 55 tools (41 classic + 14 Design Studio & Audio Studio tools) and OAuth 2.1 + optional Bearer API key support.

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

- **Name:** `Retro Diffusion` (or `Retro Diffusion Design Studio & Pixel Art MCP`)
- **Tagline:** `Direct animated pixel-art scenes, 3D PBR materials, Auto Layers, hybrid Audio Studio music/SFX, and rigged Low-Poly 3D models in your AI assistant.`
- **Description:** `Hosted Design Studio MCP server for Retro Diffusion (55 typed tools, 11 resources, 10 workflow prompts, OAuth 2.1). Generate authentic grid-aligned pixel art up to 512x512, 3D PBR Depth/Normal/ERM materials, AI-inpainted Auto Layers, animated sprites, Retro Craft assets, and rigged Low-Poly 3D models (.glb, .bbmodel, Minecraft), plus a compiled Rust headless pixel-art & animation engine and non-generative hybrid Audio Studio (CC0 recordings + 261 studio SF2 instruments + modular Rust DSP). Includes 100+ styles, free cost estimation, free pixel QA lenses, pay-per-generation balance that never expires, and optional monthly Usage Plans. Also available as the visual Design Studio web app (Hosted or BYOK with 0% markup) at https://retrodiffusion.ai/app.`
- **Endpoint:** `https://mcp.retrodiffusion.ai/mcp` (Streamable HTTP)
- **Agent Skills URL:** `https://mcp.retrodiffusion.ai/skills.md`
- **Authentication:** `OAuth 2.1` (RFC 9728 + RFC 8414 + RFC 7591 Dynamic Client Registration + PKCE S256) — plus optional `Authorization: Bearer <rdpk-key>`
- **OAuth Protected Resource Metadata:** `https://mcp.retrodiffusion.ai/.well-known/oauth-protected-resource`
- **OAuth Authorization Server Metadata:** `https://api.retrodiffusion.ai/.well-known/oauth-authorization-server`
- **Repository:** `https://github.com/Retro-Diffusion/retro-diffusion-mcp`
- **Design Studio Web App:** `https://retrodiffusion.ai/app`
- **Website / MCP Page:** `https://retrodiffusion.ai/mcp`
- **API Documentation:** `https://retrodiffusion.ai/app/guide/api`
- **Logo URL:** `https://raw.githubusercontent.com/Retro-Diffusion/retro-diffusion-mcp/master/assets/logo.png`
- **Categories:** `Image Generation`, `Game Development`, `3D Modeling`, `Audio`, `Creative Tools`
- **Tool Count:** `55` (`41` Retro Diffusion API/QA/3D + `14` Design Studio & Audio Studio engine tools)
- **Support:** `support@retrodiffusion.com` · `https://discord.gg/retrodiffusion`
- **Privacy Policy:** `https://retrodiffusion.ai/privacy` · **Terms:** `https://retrodiffusion.ai/terms`
