# Retro Diffusion Design Studio & MCP — Launch Guide

## About

Retro Diffusion is the pixel-art specialist: models and tools purpose-built to produce real, grid-aligned, palette-controlled pixel art rather than "pixel-art style" images. This hosted MCP server puts the entire **Retro Diffusion Design Studio** pipeline inside any MCP-capable assistant — Claude Code, Cursor, OpenAI Codex, VS Code, Antigravity, Windsurf, Claude.ai, ChatGPT, and more — with zero local installation. It is built by a working pixel artist and used in production by studios and platforms including Replicate, Poe (Quora), and Scenario.

## Key features

- **Real pixel art up to `512×512`**: pixel-perfect grids, controlled palettes, transparent backgrounds, and per-style size constraints (`12×12` up to `512×512`, including `320×180` 16:9 scenes)
- **Design Studio — 3 Ways to Run**:
  - **Hosted Web App (`https://retrodiffusion.ai/app`)**: visual infinite node canvas, AI director, live cost ledger, 1-click HD export
  - **BYOK (0% Markup)**: connect your own Anthropic, OpenAI, Google, or OpenRouter API key straight in the browser
  - **DIY via MCP (`https://mcp.retrodiffusion.ai/mcp`)**: full 55-tool pipeline directly in your IDE or AI client
- **Compiled Rust Headless Art Engine (`studio_art_program`)**: 16 blend modes, clipping masks, Smart Modifiers, RD Clean Rotate, Spark OKLab lighting, Mark Ferrari palette cycling, 16 visual QA lenses (`studio_view_lens`), and PNG / GIF / MP4 / `.rdart` / engine spritesheet export
- **3D PBR Materials (`materials` + `studio_relight_pbr`)**: pixel-aligned Depth, OpenGL Normal, and ERM (Emissive/Roughness/Reflectivity) maps + dynamic 3D lighting and raymarched shadows
- **Auto Layers (`layers`)**: split a single pixel-art scene into 3–6 AI-inpainted back-to-front parallax planes or isolated sprite layers
- **Hybrid Non-Generative Audio Studio (`studio_audio_program` + `studio_audio_lens`)**: 100% commercial-safe audio with CC0 public-domain recordings, 261 multi-sampled SoundFont studio instruments + 13 drum kits, modular `SynthPatch`, physics Foley, retro `sfxr`, compiled Rust DSP, and seamless LUFS-mastered loops
- **100+ styles & Advanced Animation**: walk/idle/jump/crouch/attack/destroy/custom cycles, 8-direction rotation, tilesets, Retro Craft (`$0.03`), and rigged Low-Poly 3D models (`.glb`, `.bbmodel`, `.obj`, Minecraft)
- **Free cost estimation, QA & engine compute**: check exact prices before spending; pixel QA, Rust art engine, PBR relighting, and Audio Studio are `$0`

## Use cases

- Direct complete animated pixel-art scenes, trailers, and game cutscenes with synchronized sound & music from a single prompt
- Generate game-ready sprites, 3D PBR-lit environments, parallax layers, seamless tiles, and rigged Low-Poly 3D assets directly inside an AI coding session
- Keep recurring characters visually consistent across an entire asset set (up to 9 reference images)
- Pack animated sprite frames into tight atlases so `materials` or `layers` runs in a single call with consistent normals
- Estimate and control art budgets programmatically before generating

## Getting started

1. **Zero-config OAuth 2.1 (recommended):** Add `https://mcp.retrodiffusion.ai/mcp` in Claude Code, Codex, Cursor, VS Code, Claude.ai, or ChatGPT — sign in once in your browser.
2. **Or static API key:** Create a free account at https://retrodiffusion.ai, create a key at https://retrodiffusion.ai/app/devtools (`rdpk-...`), and pass `Authorization: Bearer <key>`.
3. **Or open the visual web app:** Visit https://retrodiffusion.ai/app for Hosted or BYOK (0% markup) Design Studio.

Full per-client setup instructions: see the [README](README.md).

## API compatibility

The public MCP URL and `Authorization` header are stable across the Retro Diffusion API v1-to-v2 migration. The hosted MCP implementation defaults to v2; clients do not select an API version. V1 remains a supported rollback with no retirement plan.

The v2 migration standardizes upstream errors, preserves request IDs for support, and never retries a failed paid request against another API version. See [API_COMPATIBILITY.md](API_COMPATIBILITY.md) for the contract and rollout boundary.
