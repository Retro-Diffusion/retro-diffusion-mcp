---
name: pixel-art
description: Direct animated pixel-art scenes, 3D PBR materials, AI-inpainted Auto Layers, hybrid Audio Studio music & SFX, sprites, animations, seamless tiles, Retro Craft textures/items, UI kits, and rigged Low-Poly 3D models with the 55-tool Retro Diffusion Design Studio MCP server. Use whenever the user wants pixel art, directed animated clips/GIFs/MP4s, 3D normal/depth lighting, parallax layers, game sprites, tilesets, sprite-sheet animations, retro game audio/SFX, Minecraft-style assets, low-poly 3D models, or pixel grid repair.
---

# Directing production pixel art, audio & low-poly 3D with Retro Diffusion Design Studio MCP

Retro Diffusion produces real, grid-aligned, palette-controlled pixel art, 3D PBR materials, AI-inpainted parallax layers, hybrid non-generative music/SFX, and rigged low-poly 3D models. Read the server's `rd://skills.md` and `rd://guides/*` resources (or call `studio_docs`) whenever you need full recipes.

## Setup (only if tools are unavailable or auth fails)

1. **OAuth 2.1 (recommended):** Connect `https://mcp.retrodiffusion.ai/mcp` with no headers — sign in automatically in the browser.
2. **Static API key (optional):** Create a free account at https://retrodiffusion.ai, create a key at https://retrodiffusion.ai/app/devtools (`rdpk-...`), and pass `Authorization: Bearer <key>` (or call `authenticate(api_key)`).
3. Check balance, plan usage, and live API job slots (`2` concurrent slots on plans) with `get_balance`.
4. Also available visually as **Retro Diffusion Design Studio** at https://retrodiffusion.ai/app (Hosted or BYOK with 0% AI markup).

## Design Studio & Audio Studio Engine (`studio_*` · 14 tools · `$0` compute)

Use the compiled Rust headless engine (`rd-art-engine`) alongside Retro Diffusion v2 generation — zero Aseprite needed:

- **Plan & script scenes atomically:** `studio_expand_brief` → `studio_art_program` (`art.*`, `np`, `math` — 16 blend modes, clipping masks, Smart Modifiers, RD Clean Rotate, K-Centroid downscale, Spark OKLab lighting, Mark Ferrari palette cycling, `.rdart`/PNG/GIF/MP4/spritesheet export).
- **3D PBR Materials & Auto Layers:**
  - `run_edit_tool(tool_id="materials")` (`$0.22`, up to `512×512`) returns pixel-aligned `depth`, OpenGL `normal`, and ERM `material` (`R=Emissive, G=Roughness, B=Reflectivity`), then relight dynamically with `studio_relight_pbr` (normal-mapped lights, depth-raymarched shadows, specular water/metal highlights, rim light, emissives).
  - `run_edit_tool(tool_id="layers", num_layers=3..6, layer_mode="parallax")` (`$0.06/layer`, up to `512×512`) splits a scene into clean back-to-front AI-inpainted parallax planes or isolated sprite layers.
  - For animated sprites, pack frames tightly with `studio_pack_atlas` before calling `materials` or `layers` (all frames run in ONE `$0.22` call with consistent normals!), then unpack with `studio_unpack_atlas`.
- **Target-box & Visual QA:** `studio_target_box`, `studio_prepare_animation`, `studio_view_lens` (16 lenses including `multi_scale`, `cleanup_audit`, `mixel_audit`, `craft_audit`, `anchor_zoom`, `motion_heatmap`, `contact_sheet`, `onion_skin`), `studio_check_authenticity`, `studio_spark_fx`, `studio_workspace`.
- **Hybrid Non-Generative Audio Studio (`studio_audio_program` + `studio_audio_lens`):**
  - 100% commercial-safe audio powered by compiled Rust DSP: CC0 public-domain real recordings (`samples`), 261 multi-sampled studio instruments + 13 drum kits (`sf2:*` via `GeneralUser-GS.sf2`), custom modular `SynthPatch`, physics `foley`, retro `sfxr`, frame-exact contact hit-spotting, seamless LUFS-mastered loops, and visual audio QA (`studio_audio_lens`).
- **Built-in Slash Prompts:** `/studio_pixel_scene`, `/studio_animated_sprite`, `/studio_8dir_sprite`, `/studio_standalone_asset`, `/studio_motion_graphics_reel`, `/studio_pbr_relight`.
- **Embedded Guides:** `rd://skills.md`, `rd://guides/artist-workflow`, `rd://guides/art-program`, `rd://guides/pedro-animation`, `rd://guides/spark-fx`, `rd://guides/audio-studio`, `rd://guides/music-craft`, `rd://guide/craft-playbook`, `rd://guide/tile-families`, `rd://guide/animation-prep`, `rd://guide/pitfalls`.

## Model routing matrix (pick the right family first)

| Asset need | Recommended model/style | Native size | Price | Why |
|---|---|---|---|---|
| **Quick drafts, simple sprites/icons, lots of takes** | `rd_lite__*` | `12–512px` | `$0.05` | ~6s, up to 4/req, 1 ref. |
| **Everyday sprites, complex scenes, img2img, pixelation** | `rd_core__*` | `12–512px` any aspect | `$0.10` | ~15–20s, up to 9 refs, best `input_image` img2img. |
| **Micro creatures & non-square side props (`12–32px`)** | `rd_core__platformer` | `16×16`, `24×16`, `32×16` | `$0.10` | Crisp below `32px`; `rd_pro__platformer` collapses below ~16px and `rd_craft__item` forces square outputs. |
| **Highest-detail 16-bit characters, props, scenes (`≥32px`)** | `rd_pro__*` (`topdown`, `platformer`, `painterly`, `fantasy`, `scifi`, `isometric`, `typography`, `ui_panel`, `default`) | `32–512px` (`320×180` 16:9, `512×512`) | `$0.18` (`≤256px`) / `$0.26` (`>256px`) | Richest 30–40 color 16-bit shading, batch up to 16, up to 9 refs. |
| **Seamless terrain/wall tiles (`16–32px`)** | `rd_craft__texture` | `16×16` or `24×24` (`num_images=4`) | `$0.03` | Truly seamless by design. **Never** use `rd_pro__topdown` + `tile_x/tile_y` for ground tiles. |
| **Small square items & icons (`16–32px`)** | `rd_craft__item` | `16×16`, `24×24`, `32×32` | `$0.03` | Transparent by default; pass 2–3 approved icons in `reference_images` for set cohesion. |
| **Animate an existing sprite / 8-dir turnaround** | `rd_advanced_animation__*` | `32–256px` (match input) | `$0.10–$0.25` | `walking`/`idle`/`jump`/`crouch`/`attack`/`destroy` (`$0.14`), `custom_action`/`subtle_motion` (`$0.25`), `rotate` (`$0.10`, multiples of 8). |
| **3D PBR Materials & Auto Layers** | `run_edit_tool` (`materials` / `layers`) | up to `512×512` | `$0.22` / `$0.06/layer` | Pixel-aligned Depth/Normal/ERM maps + AI-inpainted parallax planes / object isolation. |
| **Low-Poly 3D models** | `start_lowpoly_generate` (`detailed`/`blocky` or `*_lite`) | `16–256` or `auto` | `$0.10` Lite / `$0.25+` Std | Real rigged `.glb`/`.bbmodel`/OBJ/Minecraft models; first animation rigs free. |

API-only legacy families (`rd_fast__*` `$0.03`, `rd_plus__*` `$0.06`, `rd_mini__*`, prompt-driven `rd_animation__*` `$0.07–$0.25`, `rd_tile__*` `$0.06–$0.10`) remain available when explicitly requested.

## Core workflow — always in this order

1. **Discover limits**: call `list_available_styles` or `get_style_usage(prompt_style)` — never guess size/ref caps.
2. **Estimate first**: call `estimate_inference_cost` / `estimate_edit_tool_cost` / `estimate_lowpoly_cost` (always **free**).
3. **Generate safely**:
   - Pass a unique `idempotency_key` on `create_inference` / `start_inference_job` (or `start_edit_tool_job`).
   - Use `start_inference_job` + `get_inference_job` for animations and batches; respect the `2` concurrent API slot limit on plan accounts.
   - If a call times out or URLs expire, recover with `get_inference_result(request_id)`, `list_inference_jobs`, or `list_inference_requests` — **never** auto-repeat a paid call blindly.
4. **Inspect & QA (`$0`)**: call `studio_view_lens` (`cleanup_audit`, `mixel_audit`, `multi_scale`, `anchor_zoom`, `motion_heatmap`) and `inspect_pixel_art` before approving or chaining downstream steps.
5. **Repair locally before regenerating (`$0`)**: use `studio_art_program`, `clean_stray_pixels`, `flip_pixel_art` (mirror `right → left` sprites/strips to save 25% cost), and `studio_prepare_animation` / `pad_for_animation` (`anchor="feet"`). Use `fix_pixel_art` (`$0.002` standard / `$0.005` neural) to recover native grids from softened/upscaled art.
6. **Add optional audio (`$0`)**: when building animated clips/reels with sound, author music and frame-synced SFX in `studio_audio_program` and verify with `studio_audio_lens`.

## Field-tested craft & prompting rules

- **Prompt discipline**:
  - **Never** write `"pixel art"`, `"8-bit"`, pixel sizes, or `"transparent background"` in prompts, and **never** set `bypass_prompt_expansion=true`.
  - **Never** prompt magenta, pink, or green-screen backgrounds (causes permanent color bleed into sprite edges). State `"on a plain white background"` (or `"on a plain neutral medium gray background"` for white subjects) + `remove_bg=true`.
  - Negative prompts are ignored by v2 — describe positive concrete materials and shapes instead.
- **Zero mixels (strict 1:1 pixel scale)**:
  - Every sprite placed into a scene MUST be generated at its exact native pixel dimensions for that scene — never scale a high-res sprite down onto a lower-res background.
- **Zero-seam terrain tile families**:
  - Generate `4` candidates with `rd_craft__texture` (`16×16` or `24×24`), pick the lowest `seam_x`/`seam_y` via `inspect_pixel_art`.
  - Generate plain variants via `inpainting` (`soft_inpaint=false`) using `generate_inpaint_mask(preset="border_ring", border_px=2 or 3)`.
- **Animations**:
  - Always start from a pose that makes sense for the motion (e.g., an arms-down stride for a run/walk, never a waving idle).
  - Verify with `studio_target_box` before calling `rd_advanced_animation__*`, write **motion-only** prompts, and never ping-pong directional cycles (fire, smoke, walk, projectiles).

## When things fail

- `402` insufficient balance → check `get_balance` and link https://retrodiffusion.ai/app/credits. Server-confirmed failures auto-refund.
- `422 content_rejected` → uncharged; reword plainly and retry.
- `503 provider_busy` / `provider_quota_exhausted` → wait 2–3 minutes or fall back to stills.
- `429` rate limit → honor `Retry-After` and keep concurrency ≤ `2`.
- Lost response / expired URL → call `get_inference_result(request_id)`, `list_inference_jobs`, or `list_inference_requests` before ever paying again.
