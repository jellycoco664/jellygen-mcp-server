# Jellygen AI MCP Server

Remote **Streamable HTTP MCP Server** (`https://jellygen.ai/mcp`) for generating AI videos, images, and speech directly from **Claude, Claude Code, Cursor, Codex, ChatGPT, and VS Code** — billed at **0% markup or below** (up to 58% less than fal.ai), with automatic refunds on failed runs.

- Website: [https://jellygen.ai](https://jellygen.ai)
- Interactive MCP Setup Docs: [https://jellygen.ai/docs/mcp](https://jellygen.ai/docs/mcp)
- Live Pricing Table: [https://jellygen.ai/pricing](https://jellygen.ai/pricing)
- Pricing Comparison: [Jellygen vs. fal.ai](https://jellygen.ai/compare/jellygen-vs-fal-ai)

## Quick Setup

### Claude Code (CLI)
Get an API key (`sk-jg-...`) from [https://jellygen.ai/keys](https://jellygen.ai/keys), then run:
```bash
claude mcp add --transport http jellygen https://jellygen.ai/mcp \
  --header "Authorization: Bearer sk-jg-YOUR_API_KEY"
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "jellygen": {
      "url": "https://jellygen.ai/mcp",
      "headers": {
        "Authorization": "Bearer sk-jg-YOUR_API_KEY"
      }
    }
  }
}
```

### Claude / ChatGPT (OAuth Custom Connector)
Add `https://jellygen.ai/mcp` as a custom connector and sign in with your Jellygen account.

## Included MCP Tools (10 Tools)
- `list_models` / `get_model` — Inspect available models, resolutions, and live prices (read-only)
- `get_balance` — Check remaining USD balance (read-only)
- `list_voices` — Browse Fish Audio voices with language, gender & sample MP3s (read-only)
- `create_upload_url` — Upload local reference images/videos/audio from terminal agents
- `generate_image` — Generate images (`nano-banana-2`, `nano-banana-pro`)
- `generate_video` — Generate async videos (`seedance-2.5`, `seedance-2.5-unfiltered`, `minimax-h3`, `minimax-h3-turbo`, `kling-v4`, `kling-v4-flash`, `magi-2`); failed runs auto-refund
- `generate_audio` — Expressive speech & voice cloning (`fish-drama-3`, `fish-s2.1-pro`)
- `get_task` / `list_tasks` — Poll async video progress with `wait_seconds` and fetch outputs

All generation tools support **dry-run pricing preview** before spending balance, and every connected app gets its own revocable API key with optional spending limits.

## Live Pay-As-You-Go Rates (USD)
| Model | Starting Price | Highlights |
|---|---|---|
| [MiniMax H3 Turbo](https://jellygen.ai/models/minimax-h3-turbo) | **$0.025 / sec** (480p) | 768p $0.04/s, native sound & dialogue |
| [MiniMax H3](https://jellygen.ai/models/minimax-h3) | **$0.05 / sec** (480p) | 768p $0.06/s (**25% below official**), 2K $0.13/s |
| [Magi 2](https://jellygen.ai/models/magi-2) | **$0.08 / sec** (1080p) | Native 1080p, 0% markup |
| [Seedance 2.5](https://jellygen.ai/models/seedance-2.5) | **$0.0925 / sec** (480p) | 720p $0.208/s (**56–58% cheaper than fal.ai**) |
| [Seedance 2.5 Unfiltered](https://jellygen.ai/models/seedance-2.5-unfiltered) | **$0.1028 / sec** (480p) | 0% markup, low-refusal routing |
| [Kling 4.0 Flash](https://jellygen.ai/models/kling-v4-flash) | **$0.094 / sec** (720p) | 40% cheaper than Kling 4.0, 0% markup |
| [Kling 4.0](https://jellygen.ai/models/kling-v4) | **$0.157 / sec** (720p) | 1080p $0.235/s, no $300 official minimum |
| [Nano Banana 2](https://jellygen.ai/models/nano-banana-2) | **$0.045 / image** (512) | 1K $0.067 (**up to 25% less than fal.ai**) |
| [Nano Banana Pro](https://jellygen.ai/models/nano-banana-pro) | **$0.134 / image** (1K/2K) | 4K $0.24 (**up to 20% less than fal.ai**) |
| [Fish Audio S2.1 Pro](https://jellygen.ai/models/fish-s2.1-pro) | **$15 / 1M UTF-8 bytes** | 263 licensed voices & voice cloning |
| [Fish Audio Drama 3](https://jellygen.ai/models/fish-drama-3) | **$50 / 1M UTF-8 bytes** | Expressive acting cues without reading aloud |
