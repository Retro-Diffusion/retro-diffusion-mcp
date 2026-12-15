<p align="center">
  <img src="assets/logo.png" alt="Retro Diffusion" width="96" height="96">
</p>

<h1 align="center">Retro Diffusion MCP Server</h1>

<p align="center">
  Generate <b>real pixel art</b> and <b>low-poly 3D models</b> — sprites, characters, animations, seamless tiles, Retro Craft assets, and rigged 3D models — from any MCP-capable AI assistant.<br>
  Grid-aligned pixels, controlled palettes, transparent backgrounds. Not "pixel-art style" images. The real thing.
</p>

<p align="center">
  <a href="https://retrodiffusion.ai/mcp">MCP Page</a> ·
  <a href="https://retrodiffusion.ai">Website</a> ·
  <a href="https://www.retrodiffusion.ai/app/guide/api">API Docs</a> ·
  <a href="https://github.com/Retro-Diffusion/api-examples">API Examples</a> ·
  <a href="https://discord.gg/retrodiffusion">Discord</a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=retrodiffusion&config=eyJ1cmwiOiJodHRwczovL21jcC5yZXRyb2RpZmZ1c2lvbi5haS9tY3AifQ%3D%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add to Cursor"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=retrodiffusion&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.retrodiffusion.ai%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS%20Code-Install%20MCP-007ACC?logo=visualstudiocode&logoColor=white" alt="Add to VS Code"></a>
  <img src="https://img.shields.io/badge/auth-OAuth%202.1%20%2B%20API%20Key-C4F128" alt="OAuth 2.1 + API Key">
  <img src="https://img.shields.io/badge/transport-Streamable%20HTTP-blue" alt="Streamable HTTP">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
</p>

---

This is a **hosted, remote MCP server** with **41 tools** and **OAuth 2.1** — nothing to install or run locally. Point your client at the endpoint, sign in with your Retro Diffusion account (or pass a static API key), and your assistant can browse 100+ pixel art styles, estimate costs for free, generate 2D sprites/animations/tiles, Retro Craft assets, and rigged Low-Poly 3D models, run edit tools and pixel QA/prep utilities, and repair enlarged or softened pixel art.

```
Endpoint:  https://mcp.retrodiffusion.ai/mcp     (Streamable HTTP)
Auth:      OAuth 2.1 (automatic browser sign-in)
           or Authorization: Bearer <rdpk-key>   (optional static key)
```

The hosted MCP endpoint remains backward compatible and defaults to Retro
Diffusion API v2. Its server-side version policy is described in
[API compatibility](API_COMPATIBILITY.md); existing static-key configurations
keep working unchanged.

## Sign in or get a static API key

- **Recommended (OAuth 2.1):** Just add `https://mcp.retrodiffusion.ai/mcp` with no headers in Claude, ChatGPT, Claude Code, Cursor, or VS Code. Your browser will open once to approve the connection, and you can revoke access anytime in [Developer Tools](https://retrodiffusion.ai/app/devtools).
- **Static API key (optional):** Create a free account at [retrodiffusion.ai](https://retrodiffusion.ai), open [Developer Tools](https://retrodiffusion.ai/app/devtools), click **Create API Key**, and pass `Authorization: Bearer rdpk-YOUR-KEY`.

Pricing is pay-per-generation (Retro Craft 2D `$0.03`, RD Lite `$0.05`, RD Core `$0.10`, RD Pro `$0.18`, Low-Poly 3D Lite `$0.10` / Standard from `$0.25`) with a prepaid balance that **never expires** (unthrottled for batch pipelines), or an optional monthly/annual Usage Plan (Starter `$10/mo`, Creator `$25/mo`, Studio `$60/mo`, with 2 concurrent API slots). Cost estimation and pixel QA are always free.

## Setup by client

### Claude Code

```bash
# Zero-config OAuth (opens browser on first connect)
claude mcp add --transport http retro-diffusion https://mcp.retrodiffusion.ai/mcp
```

Or install the Claude Code plugin (bundles the server plus a production pixel-art workflow skill):

```
/plugin marketplace add Retro-Diffusion/retro-diffusion-mcp
/plugin install pixel-art@retro-diffusion
```

Prefer a static key? Append `--header "Authorization: Bearer rdpk-YOUR-KEY"`.

### Cursor

Click the **Add to Cursor** badge above (opens OAuth sign-in automatically), or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "retro-diffusion": {
      "url": "https://mcp.retrodiffusion.ai/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Click the **Add to VS Code** badge above (opens OAuth sign-in automatically), or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "retro-diffusion": {
      "type": "http",
      "url": "https://mcp.retrodiffusion.ai/mcp"
    }
  }
}
```

### Claude.ai / Claude Desktop / ChatGPT

Add a Custom Connector / Remote MCP Server with URL `https://mcp.retrodiffusion.ai/mcp` — OAuth 2.1 discovery (`/.well-known/oauth-protected-resource`) handles sign-in automatically.

If you use `claude_desktop_config.json` with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "retro-diffusion": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.retrodiffusion.ai/mcp"]
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "retro-diffusion": {
      "serverUrl": "https://mcp.retrodiffusion.ai/mcp",
      "headers": { "Authorization": "Bearer rdpk-YOUR-KEY" }
    }
  }
}
```

### Anything else

Any MCP client that speaks Streamable HTTP works: URL `https://mcp.retrodiffusion.ai/mcp` (OAuth 2.1 PKCE S256 automatic discovery, or header `Authorization: Bearer rdpk-YOUR-KEY`).

## Tools

**Generate (2D images, animations & tilesets)**

| Tool | What it does |
|---|---|
| `create_inference` | Generate images, animations (GIF/sprite sheet), Retro Craft tiles/items, or tilesets. Supports `idempotency_key` and returns hosted `output_urls` + recovery `request_id` |
| `get_inference_result` | Recover or refresh signed output URLs for a completed generation without generating or charging again |
| `list_inference_requests` | List recent API activity requests (generations, edits, Pixel Fixer, 3D) to recover results after a timeout |
| `start_inference_job` | Start generation as an async job — recommended for animations and batches (supports `idempotency_key`) |
| `get_inference_job` | Poll an async job for status and hosted results |
| `list_inference_jobs` | List recent async jobs to recover a `task_id` without double-charging |
| `estimate_inference_cost` | **Free** exact price check before spending |

**Edit & Pixel Fixer**

| Tool | What it does |
|---|---|
| `list_edit_tools` | Live edit tools with fields, costs, and limits |
| `run_edit_tool` | Sync edit tool run: `image_edit`, `inpainting`, `outpainting`, `seam_tiling` (`$0.12`) · `background_remover`, `color_style_transfer` (`$0.01`) · `color_reducer`, `palette_converter`, `pixel_correction`, `k_centroid_downscale`, `rotate` (`$0.001`/run, per frame for animations) |
| `start_edit_tool_job` | Start an async edit task (recommended for `$0.12` edits; supports `idempotency_key` via `custom_id` and returns hosted `output_urls`) |
| `get_edit_tool_job` | Poll an async edit task for status and hosted results |
| `estimate_edit_tool_cost` | **Free** cost/duration estimate for any edit |
| `fix_pixel_art` | Recover native pixel grid from enlarged/softened/AI-rendered pixel art (`$0.002` standard Rust grid detector, `$0.005` neural with optional target width/height) |

**Free Deterministic Pixel QA & Prep Utilities (`$0`)**

| Tool | What it does |
|---|---|
| `inspect_pixel_art` | Programmatic pixel QA on any PNG/GIF: dimensions, partial alpha, solid background / waist-crop detection, edge-touch margins, stray specks, wrap `seam_x`/`seam_y`, and animation `colour_kept` / foot-line drift |
| `pad_for_animation` | Losslessly pad a sprite onto a larger transparent canvas (`anchor="feet"` or `"center"`) before `rd_advanced_animation__*` |
| `flip_pixel_art` | Losslessly mirror a still sprite or cell-by-cell spritesheet horizontally/vertically (cut 4-dir animation costs by 25%) |
| `clean_stray_pixels` | Remove isolated stray floating pixel specks from transparent sprites without regenerating |
| `generate_inpaint_mask` | Build exact RGBA inpainting masks: `border_ring` (2–3px locked border for zero-seam tile families), `interior` (rim-preserving mask for pixel-locked small-sprite states), or `cross_seam` (with tile roll helper) |

**Low-Poly 3D Models**

| Tool | What it does |
|---|---|
| `get_lowpoly_pricing` / `estimate_lowpoly_cost` | Check pricing and **free** cost estimates for Standard (`$0.25–$3.00`) and Lite (`$0.10`) 3D models |
| `start_lowpoly_generate` | Build a low-poly 3D model with pixel-art textures (`16–256` or `auto`) from a prompt and/or up to 4 reference images/models |
| `start_lowpoly_revise` / `start_lowpoly_animate` | Revise geometry/textures (new version) or add/change animations (first animation rigs the model for free) |
| `start_lowpoly_split` / `start_lowpoly_rerig` | Split a multi-object scene into separate rigged models, or rebuild a skeleton in place |
| `get_lowpoly_job` / `get_lowpoly_model` / `list_lowpoly_models` | Poll 3D jobs and inspect model versions and animations |
| `export_lowpoly_model` | Export `.glb` (Godot/Unity/Unreal/Blender/Web), `.bbmodel` (Blockbench), `.obj`, Minecraft resource pack, `atlas`, `turntable`, `axis_views`, `gif`, `sheet`, or `mp4` |
| `recolor_lowpoly_model` / `delete_lowpoly_animation` | Recolor a model's texture atlas (`$0.001–$0.01`) or delete an animation (free; keeps rig) |

**Styles & Account**

| Tool | What it does |
|---|---|
| `list_available_styles` / `list_available_models` / `get_style_usage` | Live catalog, per-style size/batch/ref limits, and field guidance |
| `create_user_style` / `update_user_style` / `delete_user_style` | Manage custom RD Pro template styles (`64–512px`, 1–8 reference images, optional `auto_analyze`) |
| `authenticate` / `get_balance` / `get_service_status` / `logout` | Session auth, balance + plan usage + API job slots, and service health |

**MCP Resources & Prompts**

- Read-only guide resources: `rd://guide/craft-playbook`, `rd://guide/tile-families`, `rd://guide/animation-prep`, `rd://guide/pitfalls`.
- Reusable workflow prompts: `character-turnaround-and-anims`, `seamless-tile-family`, `icon-set-from-anchors`, `pixel-locked-sprite-states`.

## Model tiers & quick craft rules

- **RD Lite (`rd_lite__*`, `$0.05`, ~6s, `12–512px`, 1 ref)**: Quick drafts, simple sprites/icons, variations.
- **RD Core (`rd_core__*`, `$0.10`, ~15–20s, `12–512px`, up to 9 refs)**: Everyday default, best `input_image` img2img, and crisp `<16–32px` micro-sprites / non-square side elevations (`24×16`, `32×16`).
- **RD Pro (`rd_pro__*`, `$0.18` up to `256px` / `$0.26` above `256px`, `12–512px`, up to 9 refs)**: Highest-detail 16-bit sprites (`≥32px`) and scenes up to `512×512` (including `320×180` 16:9, `384×256` 3:2, `512×128` 4:1).
- **Retro Craft (`rd_craft__*`, `$0.03` 2D)**: Best choice for seamless `16–32px` terrain tiles (`rd_craft__texture`) and transparent square item icons (`rd_craft__item`).
- **Never write `"pixel art"` or `"transparent background"`** in prompts, and never set `bypass_prompt_expansion=true`. State `"on a plain white background"` + `remove_bg=true` for standalone sprites, with generous empty margins and `"no ground, no floor, no shadow"`.
- **Zero-seam tile variants & small-sprite states**: use `inpainting` (`soft_inpaint=false`) with `generate_inpaint_mask` (`border_ring` or `interior`), rather than `image_edit` on tiny sprites or `rd_pro__topdown` with `tile_x`/`tile_y`.
- **Animations**: pad cramped sprites with `pad_for_animation` (`anchor="feet"`) first, write motion-only prompts, and use `flip_pixel_art` to mirror `right → left` strips cleanly.

## Who makes this

Retro Diffusion is built by [Astropulse](https://x.com/RealAstropulse) — a pixel artist with seven years of freelance experience before building the tool — and is used in production by studios and platforms including Replicate, Poe (Quora), and Scenario. It's designed by artists and held to artist-grade quality standards.

## Support

- [Discord community](https://discord.gg/retrodiffusion) — fastest answers, the founder is active daily
- [Full API reference](https://www.retrodiffusion.ai/app/guide/api) and [runnable examples](https://github.com/Retro-Diffusion/api-examples)
- [API v1/v2 compatibility](API_COMPATIBILITY.md) — v2 default, v1 support, error contract, request IDs, and retry rules
- [Service status](https://api.retrodiffusion.ai/v2/status) (no auth required)

## License

The contents of this repository (documentation and manifests) are [MIT licensed](LICENSE). The Retro Diffusion service itself is governed by its [Terms of Service](https://retrodiffusion.ai/terms).
