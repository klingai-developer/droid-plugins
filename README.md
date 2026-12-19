# Kling AI Official Factory Droid Plugins (Global & China Mainland)

Official Factory Droid plugin marketplace maintained by the **Kling AI (KLING AI Pte Ltd / Kuaishou)** Open Platform & MCP Ecosystem team.

## Installation

```bash
droid plugin marketplace add https://github.com/klingai-developer/droid-plugins
```

Install the plugin matching your Kling AI account region:

- **Global (`kling.ai`)**:
  ```bash
  droid plugin install kling-ai@klingai-droid-plugins
  ```
- **China Mainland / 国内站 (`klingai.com`)**:
  ```bash
  droid plugin install kling-ai-cn@klingai-droid-plugins
  ```

## Included Capabilities

- **Zero-Key Hosted Remote MCP (Streamable HTTP + OAuth 2.1 PKCE / DCR)**:
  - Global: `https://kling.ai/mcp/plugin` ([Setup Guide](https://kling.ai/app/mcp/guide))
  - China Mainland: `https://klingai.com/mcp/plugin` ([Setup Guide](https://klingai.com/app/mcp/guide))
- **Kling 4.5 Preview (`kling-video-v4_5_preview`)**: 3–45s multi-shot generation, 16K-token prompt adherence, and `draft_to_final_video` (480p draft -> lossless 1080p master).
- **Video, Image, Audio & Elements**: `text_to_video`, `image_to_video`, `omni_ref_video`, `motion_control`, `text_to_image`, `image_to_image` (Image 4.0), `text_to_audio`, `audio_edit` (Audio 1.0), `element_create`, `element_list`, `query_tasks`, `who_am_i`.
