---
name: spriteskin
description: Create, edit, and export playable Minecraft skins (64x64 Java PNG & 128x128 Bedrock HD .mcpack) and 64x32 AI capes using the remote SpriteSkin MCP server (https://spriteskin.com/mcp).
---

# SpriteSkin MCP Workflow

Use this skill when a user asks to generate, remix, or edit a Minecraft skin or cape through the connected `spriteskin` MCP server (`https://spriteskin.com/mcp`).

## Recommended Sequence

1. **Check account readiness first (free):**
   - Call `get_account` before any paid generation so you know the user's credit balance and exact credit cost.
   - If the user has not purchased credits yet, show them the pricing link returned by `get_account` or offer free tools (`search_skins`, `prepare_skin` + `compile_skin`).
2. **Choose the right input flow:**
   - **Text prompt (`1` credit):** Write a concise visual description covering hairstyle, eye color, outfit silhouette, palette, footwear, and accessories. Call `create_skin`.
   - **Selfie / reference photo (`1` credit, or `2` with outfit override):** If the client cannot pass image bytes directly, call `get_photo_upload_link` and share the 15-minute upload URL. Once the user confirms upload, call `create_skin`.
   - **Remix / conversational edit (`2` credits):** Pass `base_job_id` (from a prior generation) or `community_skin_id` (from `search_skins` / `get_skin`) with focused edit instructions.
   - **Custom AI Cape (`1` credit):** Call `create_cape` with a cape motif description, optionally passing `skin_job_id` to bundle skin + cape into one Bedrock `.mcpack`.
3. **Poll and deliver all playable formats (free):**
   - Call `get_job` until completed.
   - Present the signed download links clearly:
     - **Java & Bedrock `64×64` PNG** (`png_64_url`)
     - **Bedrock `128×128` HD PNG & `.mcpack`** (`png_128_hd_url`, `mcpack_128_hd_url`)
     - **Web 3D Editor link** at `https://spriteskin.com/minecraft-bedrock-skin-editor` for manual pixel touch-ups.
