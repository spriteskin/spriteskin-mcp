# SpriteSkin MCP — Minecraft Skin & AI Cape MCP Server

Connect **ChatGPT**, **Claude**, **Claude Code**, **Cursor**, **Codex CLI**, **Gemini CLI**, or any Streamable HTTP MCP client to **[SpriteSkin](https://spriteskin.com)** via OAuth 2.1 PKCE (no manual API key to copy).

Generate **64×64 Java/Bedrock PNGs**, **true 128×128 Bedrock HD `.mcpack` bundles**, **conversational skin edits**, and **64×32 AI Minecraft capes** directly from chat or your IDE.

- **Remote MCP Endpoint:** `https://spriteskin.com/mcp` (Streamable HTTP + OAuth 2.1 PKCE)
- **Official MCP Guide:** [spriteskin.com/agents](https://spriteskin.com/agents)
- **Web 3D Editor (Free):** [Bedrock 128×128 HD Skin Editor](https://spriteskin.com/minecraft-bedrock-skin-editor) · [3D Skin Designer](https://spriteskin.com/minecraft-skin-designer) · [Free Cape Maker](https://spriteskin.com/minecraft-cape-maker) · [Community Gallery](https://spriteskin.com/gallery)

---

## Why SpriteSkin MCP?

1. **True 128×128 Bedrock HD + Ready `.mcpack`** — Every `create_skin` call returns both a classic `64×64` Java/Bedrock PNG and a crisp `128×128` Bedrock HD PNG packaged as a signed `.mcpack` ready for one-tap import.
2. **Photo + Text Creation & Multi-Turn Conversational Editing** — Generate from text (`1` credit), a selfie (`1` credit), or photo + outfit prompt (`2` credits), then refine any generated, saved, or community skin in plain English via `base_job_id` or `community_skin_id`.
3. **AI Minecraft Capes (`64×32` + `.mcpack`)** — Generate custom `64×32` AI capes (`1` credit) with `create_cape`, and optionally bundle the cape with an existing `skin_job_id` into one Bedrock `.mcpack`.
4. **Zero-Cost Utility Tools** — Checking balance (`get_account`), searching community skins (`search_skins` / `get_skin`), saving existing PNGs (`save_skin`), creating 15-minute browser photo upload links (`get_photo_upload_link`), and compiling four-view turnaround sheets (`prepare_skin` / `compile_skin`) are **100% free**.

---

## Quick Start

### Claude Code

```bash
claude mcp add --transport http spriteskin https://spriteskin.com/mcp
```

Or open this repository in Claude Code and approve `.mcp.json`. Complete the OAuth 2.1 sign-in prompt in your browser on your first tool call.

### Codex CLI

```bash
codex mcp add spriteskin --url https://spriteskin.com/mcp
```

Or merge `.codex/config.toml` into your Codex configuration.

### Gemini CLI

```bash
gemini mcp add --transport http spriteskin https://spriteskin.com/mcp
```

Or install the extension manifest directly from this repository (`gemini-extension.json`).

### Cursor / VS Code / Windsurf

Add this entry to `.cursor/mcp.json` (or your IDE MCP settings):

```json
{
  "mcpServers": {
    "spriteskin": {
      "url": "https://spriteskin.com/mcp"
    }
  }
}
```

### ChatGPT & Claude.ai (Web / Mobile)

1. Open **ChatGPT** (Developer Mode / Apps) or **Claude.ai** (`Settings → Connectors`).
2. Click **Add Custom MCP** and enter:
   - **Name:** `SpriteSkin`
   - **Server URL:** `https://spriteskin.com/mcp`
   - **Authentication:** OAuth
3. Sign in with your SpriteSkin account in the browser and click **Allow & Connect**.

---

## Available MCP Tools

| Tool | Cost | Description |
|---|---:|---|
| `get_account` | Free | Read credit balance, Pro unlock status, and exact credit prices before generating. |
| `create_skin` | 1–2 credits | Text (`1`), photo (`1`), photo + outfit (`2`), or conversational edit via `base_job_id` / `community_skin_id` (`2`). Outputs `64×64` PNG, `128×128` HD PNG, and `.mcpack`. |
| `create_cape` | 1 credit | Generate a `64×32` AI Minecraft cape PNG + Bedrock `.mcpack`, optionally bundled with `skin_job_id`. |
| `get_job` | Free | Poll job status and retrieve signed download URLs for `64×64` PNG, `128×128` HD PNG, `.mcpack`, and capes. |
| `get_photo_upload_link` | Free | Create a 15-minute one-time browser upload URL for CLI/IDE clients that cannot attach local image bytes. |
| `search_skins` | Free | Search approved public skins in the [SpriteSkin Community Gallery](https://spriteskin.com/gallery) by keyword, category, or popularity. |
| `get_skin` | Free | Inspect a community skin's details, public download URL, and remix ID for conversational editing. |
| `save_skin` | Free | Import an existing `64×64` or `128×128` skin PNG into My Skins for editing or 3D preview. |
| `prepare_skin` | Free | Return a 2:1 four-view turnaround prompt for agents with built-in image generators. |
| `compile_skin` | Free | Compile a wide 2:1 four-view PNG turnaround sheet into a playable `64×64` Slim skin PNG (`0` credits). |

---

## Optional Agent Skill

This repository also ships a companion skill in [`skills/spriteskin/SKILL.md`](./skills/spriteskin/SKILL.md) that teaches AI coding agents how to check balances, collect selfies via `get_photo_upload_link`, iterate cleanly with `base_job_id`, and deliver both Java `64×64` PNG and Bedrock `128×128` HD `.mcpack` files.

```bash
npx skills add spriteskin/spriteskin-mcp --skill spriteskin
```

---

## Security & Privacy

- **OAuth 2.1 PKCE Only:** Agents never see your password or payment details and cannot initiate purchases or charge your card.
- **Instant Revocation:** Manage or disconnect any connected AI client anytime at [spriteskin.com/dashboard/settings](https://spriteskin.com/dashboard/settings).
- **One-Time Credits, No Subscription:** Credit packs start at `$3.99` (never expire), and failed generations are refunded automatically. See [spriteskin.com/pricing](https://spriteskin.com/pricing).

---

## License

Configuration files, documentation, and the companion agent skill in this repository are licensed under the [MIT License](./LICENSE). The hosted MCP service runs on [spriteskin.com](https://spriteskin.com). Not an official Minecraft product; not approved by or associated with Mojang or Microsoft.
