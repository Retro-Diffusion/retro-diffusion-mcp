---
name: pixel-art
description: Generate, animate, edit, QA, and repair real pixel art and low-poly 3D game assets (sprites, characters, animations, seamless tiles, Retro Craft textures/items, UI kits, 3D models) with the Retro Diffusion MCP tools. Use whenever the user wants pixel art, game sprites, seamless tilesets, sprite-sheet animations, retro/8-bit/16-bit game assets, Minecraft-style items/textures/mobs, low-poly 3D models, or needs enlarged/softened pixel art restored to its native grid — including setup help if RD_API_KEY is not configured yet.
---

# Generating production pixel art & low-poly 3D with Retro Diffusion

Retro Diffusion produces real, grid-aligned, palette-controlled pixel art and low-poly 3D models with pixel-art textures. Use the MCP tools below in order, and read the server's `rd://guide/*` resources whenever you need full recipes.

## Setup (only if tools are unavailable or auth fails)

1. The user needs an API key: create an account at https://retrodiffusion.ai, then create a key at https://retrodiffusion.ai/app/devtools (keys start with `rdpk-`).
2. Pass the key via `RD_API_KEY` / `Authorization: Bearer <key>` header, or call `authenticate(api_key)` in the session.
3. Check balance, plan usage, and live API job slots (`2` concurrent slots on plans) with `get_balance`.

## Model routing matrix (pick the right family first)

| Asset need | Recommended model/style | Native size | Price | Why |
|---|---|---|---|---|
| **Quick drafts, simple sprites/icons, lots of takes** | `rd_lite__*` | `12–512px` | `$0.05` | ~6s, up to 4/req, 1 ref. |
| **Everyday sprites, complex scenes, img2img, pixelation** | `rd_core__*` | `12–512px` any aspect | `$0.10` | ~15–20s, up to 9 refs, best `input_image` img2img. |
| **Micro creatures & non-square side props (`12–32px`)** | `rd_core__platformer` | `16×16`, `24×16`, `32×16` | `$0.10` | Crisp below `32px`; `rd_pro__platformer` collapses below ~16px and `rd_craft__item` forces square outputs. |
| **Highest-detail 16-bit characters, props, scenes (`≥32px`)** | `rd_pro__*` (`topdown`, `platformer`, `painterly`, `default`) | `32–512px` (`320×180` 16:9, `512×512`) | `$0.18` (`≤256px`) / `$0.26` (`>256px`) | Richest 30–40 color 16-bit shading, batch up to 16, up to 9 refs. |
| **Seamless terrain/wall tiles (`16–32px`)** | `rd_craft__texture` | `16×16` or `24×24` (`num_images=4`) | `$0.03` | Truly seamless by design. **Never** use `rd_pro__topdown` + `tile_x/tile_y` for ground tiles (it draws framed bevel blocks). |
| **Small square items & icons (`16–32px`)** | `rd_craft__item` | `16×16`, `24×24`, `32×32` | `$0.03` | Transparent by default; pass 2–3 approved icons in `reference_images` for set cohesion. |
| **Animate an existing sprite / 8-dir turnaround** | `rd_advanced_animation__*` | `32–256px` (match input) | `$0.10–$0.25` | `walking`/`idle`/`jump`/`crouch`/`attack`/`destroy` (`$0.14`), `custom_action`/`subtle_motion` (`$0.25`), `rotate` (`$0.10`, multiples of 8). |
| **Low-Poly 3D models** | `start_lowpoly_generate` (`detailed`/`blocky` or `*_lite`) | `16–256` or `auto` | `$0.10` Lite / `$0.25+` Std | Real rigged `.glb`/`.bbmodel`/OBJ/Minecraft models; first animation rigs free. |

API-only legacy families (`rd_fast__*` `$0.03`, `rd_plus__*` `$0.06`, `rd_mini__*`, prompt-driven `rd_animation__*` `$0.07–$0.25`, `rd_tile__*` `$0.06–$0.10`) remain available when explicitly requested (e.g. `rd_fast__1_bit` or `rd_tile__tileset_advanced`).

## Core workflow — always in this order

1. **Discover limits**: call `list_available_styles` or `get_style_usage(prompt_style)` — never guess size/ref caps.
2. **Estimate first**: call `estimate_inference_cost` / `estimate_edit_tool_cost` / `estimate_lowpoly_cost` (always **free**).
3. **Generate safely**:
   - Pass a unique `idempotency_key` on `create_inference` / `start_inference_job` (or `start_edit_tool_job`).
   - Use `start_inference_job` + `get_inference_job` for animations and batches; respect the `2` concurrent API slot limit on plan accounts.
   - If a call times out or URLs expire, recover with `get_inference_result(request_id)`, `list_inference_jobs`, or `list_inference_requests` — **never** auto-repeat a paid call blindly.
4. **Inspect & QA (`$0`)**: call `inspect_pixel_art` on downloaded outputs to catch partial alpha, solid backgrounds, waist-cropping, edge-touching, stray specks, bad wrap seams (`seam_x`/`seam_y`), and animation color/foot drift before approving or chaining downstream steps.
5. **Repair locally before regenerating (`$0`)**: use `clean_stray_pixels`, `flip_pixel_art` (mirror `right → left` sprites/strips to save 25% cost), and `pad_for_animation` (`anchor="feet"`). Use `fix_pixel_art` (`$0.002` standard / `$0.005` neural) to recover native grids from softened/upscaled art.
6. **Edit with the right tool**:
   - Prefer async `start_edit_tool_job` + `get_edit_tool_job` for `$0.12` edits (`inpainting`, `image_edit`, `outpainting`, `seam_tiling`).
   - `background_remover` / `color_style_transfer` cost `$0.01`; `color_reducer`, `palette_converter`, `pixel_correction`, `k_centroid_downscale`, `rotate` cost `$0.001` per run (per frame for animations).

## Field-tested craft & prompting rules

- **Prompt discipline**:
  - **Never** write `"pixel art"`, `"8-bit"`, pixel sizes, or `"transparent background"` in prompts, and **never** set `bypass_prompt_expansion=true`.
  - Negative prompts are ignored by v2 — describe positive concrete materials and shapes instead.
  - Standalone sprites: state `"on a plain white background"` + `remove_bg=true` + `"full-body head-to-toe visible, occupying about 70% of canvas height with wide empty margin all around, never cropped at waist, no ground, no floor, no cast shadow under feet"`.
  - Reuse `seed` to iterate on one composition while changing only the prompt.
- **Zero-seam terrain tile families**:
  - Generate `4` candidates with `rd_craft__texture` (`16×16` or `24×24`), pick the lowest `seam_x`/`seam_y` via `inspect_pixel_art`.
  - Generate plain variants via `inpainting` (`soft_inpaint=false`) using `generate_inpaint_mask(preset="border_ring", border_px=2 or 3)` so the outer border stays pixel-identical (guaranteed `0.00` join seam and zero color drift). Do **not** pass a base tile in `reference_images` on `rd_craft__texture` (causes neon/luma drift).
  - Fix stubborn wrap seams with `seam_tiling` or `generate_inpaint_mask(preset="cross_seam")` (rolls tile by half, inpaints the center seam with `soft_inpaint=false`, then unrolls).
  - Avoid `"layered strata"`/`"sedimentary"` (triggers bricks/seam breaks), `"speckled"`/`"flecks"` (lone-pixel noise — use `"organic clusters"`), and `"vein"` (repeating icon).
- **Pixel-locked small sprite states vs. scene variants**:
  - Scene or large-sprite variants (seasons, day/night): generate base once, derive via `image_edit` (`"keep exact same composition"`).
  - Small sprites (`≤32px`, HUD icons, recolors): `image_edit` can return an opaque white background and blur outlines; use **`inpainting` (`soft_inpaint=false`)** with `generate_inpaint_mask(preset="interior", rim_px=1)` to preserve outlines and transparency pixel-for-pixel.
- **Animations & turnarounds**:
  - Pad cramped sprites (`<3px` margin) with `pad_for_animation(anchor="feet")` before animating (e.g., `16px` sprite → `32×32`; `~24×38px` hero → `64×64` `foot_margin=10`). Don't over-pad (excess void causes hallucinated effects).
  - Write **motion-only** prompts (never re-describe clothes/colors). For attacks: *"returning cleanly to ready stance"*. For front/back walks: *"facing strictly front-on, never turning sideways"*. For flyers/swimmers/props: use `idle` or `subtle_motion`, never `walking`.
  - `frames_duration`: `8` loops, `6` attacks/runs, `4` hurt/crouch, `10–12` ambient.
  - `rd_advanced_animation__rotate`: rotates relative to the input's facing (straight-front puts cardinals on the 3×3 cross / frames `2, 4, 6, 8`; 45° input shifts cardinals to the corners). For multi-colored humanoids, `rd_pro`/`rd_core` `up`+`right` with `reference_images` + `flip_pixel_art` (`right → left`) preserves richer palettes.
- **Reference & palette hygiene**:
  - Keep `reference_images` role-pure (unrelated diagonal icons or bottles leak geometry into new sprites).
  - Avoid `input_palette` and `color_style_transfer` on organic textures (crushes shading/palettes).
  - `create_user_style` supports `64–512px`, `1–8` style references of any size, optional `auto_analyze=true`, and is account-scoped — prefer `reference_images` on `rd_core`/`rd_pro` for `<64px` sprites.

## When things fail

- `402` insufficient balance → check `get_balance` and link https://retrodiffusion.ai/app/credits. Server-confirmed failures auto-refund.
- `422 content_rejected` → uncharged; reword plainly and retry.
- `503 provider_busy` / `provider_quota_exhausted` → wait 2–3 minutes (common on `rotate`) or fall back to stills.
- `429` rate limit → honor `Retry-After` and keep concurrency ≤ `2`.
- Lost response / expired URL → call `get_inference_result(request_id)`, `list_inference_jobs`, or `list_inference_requests` before ever paying again.
