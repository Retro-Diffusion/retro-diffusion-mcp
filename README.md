<p align="center">
  <img src="assets/logo.png" alt="Retro Diffusion" width="96" height="96">
</p>

<h1 align="center">Retro Diffusion Studio &amp; MCP Server</h1>

<p align="center">
  Direct <b>animated pixel-art scenes</b>, <b>3D PBR materials</b>, <b>AI-inpainted parallax layers</b>, <b>hybrid music &amp; SFX</b>, and <b>rigged low-poly 3D models</b> from any MCP-capable AI assistant — or in the visual <a href="https://retrodiffusion.ai/app">Retro Diffusion Design Studio</a>.<br>
  Grid-aligned pixels, controlled palettes, transparent backgrounds, and a compiled Rust art &amp; audio engine. Not "pixel-art style" images. The real thing.
</p>

<p align="center">
  <a href="https://retrodiffusion.ai/app">Design Studio</a> ·
  <a href="https://retrodiffusion.ai/mcp">MCP Page</a> ·
  <a href="https://mcp.retrodiffusion.ai/skills.md">Agent Skills</a> ·
  <a href="https://www.retrodiffusion.ai/app/guide/api">API Docs</a> ·
  <a href="https://github.com/Retro-Diffusion/api-examples">API Examples</a> ·
  <a href="https://discord.gg/retrodiffusion">Discord</a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=retrodiffusion&config=eyJ1cmwiOiJodHRwczovL21jcC5yZXRyb2RpZmZ1c2lvbi5haS9tY3AifQ%3D%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add to Cursor"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=retrodiffusion&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.retrodiffusion.ai%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS%20Code-Install%20MCP-007ACC?logo=visualstudiocode&logoColor=white" alt="Add to VS Code"></a>
  <img src="https://img.shields.io/badge/tools-55%20MCP%20Tools-C4F128" alt="55 MCP Tools">
  <img src="https://img.shields.io/badge/auth-OAuth%202.1%20%2B%20API%20Key-008BFF" alt="OAuth 2.1 + API Key">
  <img src="https://img.shields.io/badge/transport-Streamable%20HTTP-blue" alt="Streamable HTTP">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
</p>

---

This is a **hosted, remote MCP server** with **55 tools** (**41** Retro Diffusion v2 + Low-Poly 3D + QA tools + **14** Design Studio & Audio Studio tools), **11 guide resources**, **10 slash workflow prompts**, and **OAuth 2.1** — nothing to install or run locally.

Point your AI client at the endpoint, sign in with your Retro Diffusion account (or pass a static API key), and your assistant gets the exact same production pipeline that powers **Retro Diffusion Design Studio**:
- **RD Pro up to `512×512`** (`12–512px`, `320×180` 16:9, `512×512` detailed scenes), plus RD Core, RD Lite, Retro Craft, Advanced Animation, and rigged Low-Poly 3D models.
- **3D PBR Materials (`materials` + `studio_relight_pbr`)**: generate pixel-aligned **Depth**, OpenGL **Normal**, and **ERM** (`Emissive` / `Roughness` / `Reflectivity`) maps from any pixel art and relight scenes dynamically with raymarched shadows and specular highlights.
- **Auto Layers (`layers`)**: split a single pixel-art image into 3–6 AI-inpainted back-to-front parallax planes or isolated sprite layers.
- **Compiled Rust Headless Pixel-Art Engine (`studio_art_program`)**: 16 blend modes, clipping masks, non-destructive Smart Modifiers, RD Clean Rotate, Spark OKLab lighting, Mark Ferrari palette cycling, 16 visual QA lenses (`studio_view_lens`), tight animation atlas packing, and direct PNG / GIF / MP4 / `.rdart` / spritesheet export — zero Aseprite required.
- **Hybrid Non-Generative Audio Studio (`studio_audio_program` + `studio_audio_lens`)**: 100% commercial-safe audio powered by compiled Rust DSP — CC0 public-domain real-world recordings, 261 multi-sampled SoundFont studio instruments + 13 drum kits (`GeneralUser-GS.sf2`), modular `SynthPatch`, physics-driven `foley`, retro `sfxr`, frame-exact hit-spotting, and seamless LUFS-mastered loops.

```text
Endpoint:  https://mcp.retrodiffusion.ai/mcp       (Streamable HTTP)
Skills:    https://mcp.retrodiffusion.ai/skills.md (also MCP resource rd://skills.md)
Auth:      OAuth 2.1 (automatic browser sign-in)
           or Authorization: Bearer <rdpk-key>     (optional static key)
```

The hosted MCP endpoint remains 100% backward compatible with all 41 classic tools and defaults to Retro Diffusion API v2. Its server-side version policy is described in [API compatibility](API_COMPATIBILITY.md); existing static-key configurations keep working unchanged.

## Design Studio — 3 Ways to Run

Every tool in this MCP server powers [Retro Diffusion Design Studio](https://retrodiffusion.ai/app). Choose how you want to direct scenes:

| Mode | Where | How It Works |
|---|---|---|
| **01 / Hosted Web App** | [retrodiffusion.ai/app](https://retrodiffusion.ai/app) | Visual infinite node canvas with live AI director, expandable scene stacks, visual QA checks, real-time cost ledger, and 1-click HD export (PNG / GIF / MP4 / `.rdart`). |
| **02 / BYOK (0% Markup)** | Inside [retrodiffusion.ai/app](https://retrodiffusion.ai/app) | Plug in your own **Anthropic**, **OpenAI**, **Google**, or **OpenRouter** API key (AES-256 encrypted locally in-browser or memory-only relay). **0% AI markup** — pay upstream model cost directly. |
| **03 / DIY via MCP** | `https://mcp.retrodiffusion.ai/mcp` | Run the full 55-tool Design Studio, Rust Art Engine, 3D PBR relighting, Auto Layers, and Audio Studio directly inside **Claude Code**, **Cursor**, **Codex**, **VS Code**, **Antigravity**, **Windsurf**, **Claude.ai**, or **ChatGPT**. |

## Sign in or get a static API key

- **Recommended (OAuth 2.1):** Just add `https://mcp.retrodiffusion.ai/mcp` with no headers in Claude, ChatGPT, Claude Code, Codex, Cursor, or VS Code. Your browser will open once to approve the connection, and you can revoke access anytime in [Developer Tools](https://retrodiffusion.ai/app/devtools).
- **Static API key (optional):** Create a free account at [retrodiffusion.ai](https://retrodiffusion.ai), open [Developer Tools](https://retrodiffusion.ai/app/devtools), click **Create API Key**, and pass `Authorization: Bearer rdpk-YOUR-KEY` (or `X-RD-Token: rdpk-YOUR-KEY`).

Pricing is pay-per-generation (Retro Craft 2D `$0.03`, RD Lite `$0.05`, RD Core `$0.10`, RD Pro `$0.18` up to `256px` / `$0.26` up to `512px`, Materials `$0.22`, Layers `$0.06/layer`, Low-Poly 3D Lite `$0.10` / Standard from `$0.25`) with a prepaid balance that **never expires** (unthrottled for batch pipelines), or an optional monthly/annual Usage Plan (Starter `$10/mo`, Creator `$25/mo`, Studio `$60/mo`, with 2 concurrent API slots). Cost estimation, pixel QA, the Rust art engine, PBR relighting, and Audio Studio rendering are all **$0** over MCP.

## Setup by client

### Claude Code

```bash
# Zero-config OAuth (opens browser on first connect)
claude mcp add --transport http retro-diffusion https://mcp.retrodiffusion.ai/mcp
```

Or install the Claude Code plugin (bundles the server plus the Design Studio & pixel-art craft workflow skill):

```text
/plugin marketplace add Retro-Diffusion/retro-diffusion-mcp
/plugin install pixel-art@retro-diffusion
```

Prefer a static key? Append `--header "Authorization: Bearer rdpk-YOUR-KEY"`.

### OpenAI Codex CLI

```bash
codex mcp add retro-diffusion --url https://mcp.retrodiffusion.ai/mcp
```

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

### Antigravity

Add to `mcp_config.json`:

```json
{
  "mcpServers": {
    "retro-diffusion": {
      "serverUrl": "https://mcp.retrodiffusion.ai/mcp"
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

## Tools (55 Total)

### Design Studio & Audio Studio Engine (14 tools · `$0` compute)

Powered by the compiled Rust headless engine (`rd-art-engine`) — zero Aseprite or local install required.

| Tool | What it does |
|---|---|
| `studio_art_program` | Run sandboxed pixel-art & animation scripts (`art.*`, `np`, `math`) with 16 blend modes, clipping masks, Smart Modifiers, Spark OKLab lighting, Mark Ferrari palette cycling, and PNG / GIF / MP4 / `.rdart` / `.zip` / engine spritesheet export |
| `studio_workspace` | Store, alias, inspect, and list alpha-separated scene objects across workspace handles |
| `studio_target_box` | Draw and inspect labeled crop + directional motion-margin boxes **before** calling `rd_advanced_animation__*` or regional `inpainting` |
| `studio_prepare_animation` | Crop and pad any sprite or isolated layer object cleanly with arbitrary rectangular canvas and directional margin |
| `studio_pack_atlas` | Tightly pack multi-frame sprite animations (with cropped transparent margins + gutters) into `<=320px`/`<=512px` sheets so `materials` or `layers` runs in **one** API call |
| `studio_unpack_atlas` | Unpack atlas-processed PBR maps or layer cutouts back into exact per-frame handles |
| `studio_relight_pbr` | Real 3D normal-mapped lighting, depth-raymarched terrain shadows, specular water/metal reflections, rim light, depth occlusion, and emissives using `materials` PBR maps |
| `studio_view_lens` | 16 diagnostic visual QA lenses: `multi_scale`, `target_box`, `cleanup_audit` (4× over Magenta/Black/White), `mixel_audit`, `craft_audit`, `palette_map`, `value_silhouette`, `scene_separation`, `anchor_zoom` (12× rulers), `tile_wrap`, `motion_heatmap`, `animation_arcs`, `contact_sheet`, `before_after`, `onion_skin`, `multiscale_workbench` |
| `studio_check_authenticity` | Anti-Realism gate, Mixel/2×-scale detector, Pedro Medeiros Craft QA, and multi-frame white-halo + frozen-frame animation checks |
| `studio_spark_fx` | Spark OKLab hue-family palette-ramp lighting, procedural candle/field flames, and mask-scoped Mark Ferrari palette cycling |
| `studio_audio_program` | **Retro Diffusion Audio Studio**: 100% non-generative, commercial-safe hybrid audio engine — CC0 public-domain real recordings (`samples`), 261 multi-sampled studio instruments + 13 drum kits (`sf2:*` via `GeneralUser-GS.sf2`), custom modular `SynthPatch`, physics `foley`, retro `sfxr`, compiled Rust DSP (FDN reverb, Cytomic SVF, 4× true-peak limiter, ITU-R BS.1770 LUFS mastering), frame-synced SFX, and seamless loop exports (`.wav` / muxed `.mp4`) |
| `studio_audio_lens` | Visual audio QA sheet: spectrogram, waveform, LUFS loudness, true-peak ceiling, and loop-seam click check |
| `studio_docs` | Read embedded Design Studio craft, `art_program`, Pedro animation, Spark FX, and Audio Studio reference guides |
| `studio_expand_brief` | Expand a short user prompt into a structured Design Studio creative & technical plan (with conditional sound design when audio/clips are requested) |

### Generate (2D images, animations & tilesets · 7 tools)

| Tool | What it does |
|---|---|
| `create_inference` | Generate images, animations (GIF/sprite sheet), Retro Craft tiles/items, or tilesets up to `512×512`. Supports `idempotency_key` and returns hosted `output_urls` + recovery `request_id` |
| `get_inference_result` | Recover or refresh signed output URLs for a completed generation without generating or charging again |
| `list_inference_requests` | List recent API activity requests (generations, edits, Pixel Fixer, 3D) to recover results after a timeout |
| `start_inference_job` | Start generation as an async job — recommended for animations and batches (supports `idempotency_key`) |
| `get_inference_job` | Poll an async job for status and hosted results |
| `list_inference_jobs` | List recent async jobs to recover a `task_id` without double-charging |
| `estimate_inference_cost` | **Free** exact price check before spending |

### Edit, 3D PBR Materials, Auto Layers & Pixel Fixer (6 tools)

| Tool | What it does |
|---|---|
| `list_edit_tools` | Live edit tools with fields, costs, and limits |
| `run_edit_tool` | Sync edit tool run: `materials` (`$0.22` — pixel-aligned Depth, OpenGL Normal, and ERM Emissive/Roughness/Reflectivity PBR maps, up to `512×512`), `layers` (`$0.06/layer`, 3–6 AI-inpainted back-to-front parallax or object layers, up to `512×512`), `image_edit`, `inpainting`, `outpainting`, `seam_tiling` (`$0.12`), `background_remover`, `color_style_transfer` (`$0.01`), `color_reducer`, `palette_converter`, `pixel_correction`, `k_centroid_downscale`, `rotate` (`$0.001`/run, per frame for animations) |
| `start_edit_tool_job` | Start an async edit task (recommended for `$0.12+` edits, `materials`, and `layers`; supports `idempotency_key` via `custom_id`) |
| `get_edit_tool_job` | Poll an async edit task for status and hosted results |
| `estimate_edit_tool_cost` | **Free** cost/duration estimate for any edit |
| `fix_pixel_art` | Recover native pixel grid from enlarged/softened/AI-rendered pixel art (`$0.002` standard Rust grid detector, `$0.005` neural with optional target width/height) |

### Free Deterministic Pixel QA & Prep Utilities (5 tools · `$0`)

| Tool | What it does |
|---|---|
| `inspect_pixel_art` | Programmatic pixel QA on any PNG/GIF: dimensions, partial alpha, solid background / waist-crop detection, edge-touch margins, stray specks, wrap `seam_x`/`seam_y`, and animation `colour_kept` / foot-line drift |
| `pad_for_animation` | Losslessly pad a sprite onto a larger transparent canvas (`anchor="feet"` or `"center"`) before `rd_advanced_animation__*` |
| `flip_pixel_art` | Losslessly mirror a still sprite or cell-by-cell spritesheet horizontally/vertically (cut 4-dir animation costs by 25%) |
| `clean_stray_pixels` | Remove isolated stray floating pixel specks from transparent sprites without regenerating |
| `generate_inpaint_mask` | Build exact RGBA inpainting masks: `border_ring` (2–3px locked border for zero-seam tile families), `interior` (rim-preserving mask for pixel-locked small-sprite states), or `cross_seam` (with tile roll helper) |

### Low-Poly 3D Models (13 tools)

| Tool | What it does |
|---|---|
| `get_lowpoly_pricing` / `estimate_lowpoly_cost` | Check pricing and **free** cost estimates for Standard (`$0.25–$3.00`) and Lite (`$0.10`) 3D models |
| `start_lowpoly_generate` | Build a low-poly 3D model with pixel-art textures (`16–256` or `auto`) from a prompt and/or up to 4 reference images/models |
| `start_lowpoly_revise` / `start_lowpoly_animate` | Revise geometry/textures (new version) or add/change animations (first animation rigs the model for free) |
| `start_lowpoly_split` / `start_lowpoly_rerig` | Split a multi-object scene into separate rigged models, or rebuild a skeleton in place |
| `get_lowpoly_job` / `get_lowpoly_model` / `list_lowpoly_models` | Poll 3D jobs and inspect model versions and animations |
| `export_lowpoly_model` | Export `.glb` (Godot/Unity/Unreal/Blender/Web), `.bbmodel` (Blockbench), `.obj`, Minecraft resource pack, `atlas`, `turntable`, `axis_views`, `gif`, `sheet`, or `mp4` |
| `recolor_lowpoly_model` / `delete_lowpoly_animation` | Recolor a model's texture atlas (`$0.001–$0.01`) or delete an animation (free; keeps rig) |

### Styles & Account (10 tools)

| Tool | What it does |
|---|---|
| `list_available_styles` / `list_available_models` / `get_style_usage` | Live catalog, per-style size/batch/ref limits, and field guidance |
| `create_user_style` / `update_user_style` / `delete_user_style` | Manage custom RD Pro template styles (`64–512px`, 1–8 reference images, optional `auto_analyze`) |
| `authenticate` / `get_balance` / `get_service_status` / `logout` | Session auth, balance + plan usage + API job slots, and service health |

## MCP Resources & Slash Prompts

- **Design Studio Skills & Guides (7 resources):**
  - `rd://skills.md` (also live over HTTP at [https://mcp.retrodiffusion.ai/skills.md](https://mcp.retrodiffusion.ai/skills.md))
  - `rd://guides/artist-workflow` · `rd://guides/art-program` · `rd://guides/pedro-animation` · `rd://guides/spark-fx` · `rd://guides/audio-studio` · `rd://guides/music-craft`
- **Classic Craft Guides (4 resources):**
  - `rd://guide/craft-playbook` · `rd://guide/tile-families` · `rd://guide/animation-prep` · `rd://guide/pitfalls`
- **Design Studio Workflow Prompts (6 prompts):**
  - `studio_pixel_scene` · `studio_animated_sprite` · `studio_8dir_sprite` · `studio_standalone_asset` · `studio_motion_graphics_reel` · `studio_pbr_relight`
- **Classic Workflow Prompts (4 prompts):**
  - `character-turnaround-and-anims` · `seamless-tile-family` · `icon-set-from-anchors` · `pixel-locked-sprite-states`

## Model tiers & quick craft rules

- **RD Lite (`rd_lite__*`, `$0.05`, ~6s, `12–512px`, 1 ref)**: Quick drafts, simple sprites/icons, variations.
- **RD Core (`rd_core__*`, `$0.10`, ~15–20s, `12–512px`, up to 9 refs)**: Everyday default, best `input_image` img2img, and crisp `<16–32px` micro-sprites / non-square side elevations (`24×16`, `32×16`).
- **RD Pro (`rd_pro__*`, `$0.18` up to `256px` / `$0.26` above `256px`, `12–512px`, up to 9 refs)**: Highest-detail 16-bit sprites (`≥32px`) and scenes up to `512×512` (including `320×180` 16:9, `384×256` 3:2, `512×128` 4:1).
- **Retro Craft (`rd_craft__*`, `$0.03` 2D)**: Best choice for seamless `16–32px` terrain tiles (`rd_craft__texture`) and transparent square item icons (`rd_craft__item`).
- **3D PBR Materials & Auto Layers**: run `run_edit_tool(tool_id="materials")` (`$0.22`, max `512px`) for pixel-aligned depth/normal/ERM maps + `studio_relight_pbr`, or `run_edit_tool(tool_id="layers")` (`$0.06/layer`, 3–6 layers) for clean AI-inpainted parallax planes and object cutouts. For animated sprites, pack frames tightly with `studio_pack_atlas` so all frames process in a single `$0.22` call with consistent normals!
- **Never write `"pixel art"` or `"transparent background"`** in prompts, and never set `bypass_prompt_expansion=true`. State `"on a plain white background"` + `remove_bg=true` for standalone sprites, with generous empty margins and `"no ground, no floor, no shadow"`.
- **Zero-mixel rule**: every sprite placed into a scene must share the exact 1:1 native pixel grid of the scene — never scale down or up mismatched pixel resolutions.
- **Animations**: inspect with `studio_target_box` / `studio_prepare_animation` or `pad_for_animation` (`anchor="feet"`) first, write motion-only prompts, and use `flip_pixel_art` to mirror `right → left` strips cleanly.

## Who makes this

Retro Diffusion is built by [Astropulse](https://x.com/RealAstropulse) — a pixel artist with seven years of freelance experience before building the tool — and is used in production by studios and platforms including Replicate, Poe (Quora), and Scenario. It's designed by artists and held to artist-grade quality standards.

## Support

- [Retro Diffusion Design Studio](https://retrodiffusion.ai/app) — Hosted web app + BYOK (0% markup)
- [Discord community](https://discord.gg/retrodiffusion) — fastest answers, the founder is active daily
- [Full API reference](https://www.retrodiffusion.ai/app/guide/api) and [runnable examples](https://github.com/Retro-Diffusion/api-examples)
- [API v1/v2 compatibility](API_COMPATIBILITY.md) — v2 default, v1 support, error contract, request IDs, and retry rules
- [Service status](https://api.retrodiffusion.ai/v2/status) (no auth required)

## License

The contents of this repository (documentation and manifests) are [MIT licensed](LICENSE). The Retro Diffusion service itself is governed by its [Terms of Service](https://retrodiffusion.ai/terms).
