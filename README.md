# Seedance 2.5 for Claude Code, Claude and ChatGPT: MCP server and plugin

[![Seedance 2 MCP connector](https://glama.ai/mcp/connectors/net.seedance2/seedance2/badges/score.svg)](https://glama.ai/mcp/connectors/net.seedance2/seedance2)

Make **Seedance 2.5** and **Seedance 2.0** videos, and AI images, from inside your AI assistant. The plugin connects your assistant to the [Seedance 2](https://www.seedance2.net) MCP server and adds skills that know how to prompt Seedance, quote credit prices and deliver the finished clip in the chat.

**Fastest way, in Claude:** Settings → Connectors → Add custom connector → paste `https://www.seedance2.net/mcp` → Connect and sign in. Connecting is free, there is no API key, and new accounts get 6 free credits. Then ask Claude for a video. Setup for every client: https://www.seedance2.net/plugin

- Text to video, image to video (first and last frame) and reference to video (images, video, audio)
- Seedance 2.5 clips up to 30 s, Seedance 2.0 up to 15 s, up to 1080p, optional generated audio
- Other models on the same credit balance: Veo 3.1, Kling, Wan, MiniMax, Gemini Omni, Nano Banana, GPT Image, Seedream
- No API key: sign in with a Seedance 2 account

## Use Seedance 2.5 in Claude Code

1. Add the server: `claude mcp add --transport http seedance2 https://www.seedance2.net/mcp`
2. Run `/mcp`, pick `seedance2` and sign in (new accounts get 6 free credits).
3. Ask for a clip, for example: "Make a 10-second Seedance 2.5 video of a paper boat in a rain gutter, low angle, rain sound, 9:16."

Claude Code quotes the credit price, calls `generate_video`, waits for the render and gives you the MP4 link. Guide: https://www.seedance2.net/claude-code/seedance-2-5

## How to use Seedance in ChatGPT

1. In ChatGPT, create a connector named `Seedance 2` with the URL `https://www.seedance2.net/mcp`. Where the menu sits depends on your plan; screens for each plan: https://www.seedance2.net/plugin
2. Sign in with your Seedance 2 account and approve the connection (new accounts get 6 free credits, no card).
3. In a new chat, turn the Seedance 2 connector on and ask for a video.

Guide: https://www.seedance2.net/chatgpt/seedance-2-5

## How to use Seedance 2.5 in Claude

In Claude on the web, desktop or mobile: Settings → Connectors → Add custom connector, name `Seedance 2`, URL `https://www.seedance2.net/mcp`, Connect and sign in. Then ask for a video in any chat. Guide: https://www.seedance2.net/claude/seedance-2-5

**Can Claude make videos?** Not on its own: Claude has no video model. With this connector it can make real video clips with sound using Seedance 2.5, Seedance 2.0, Veo 3.1, Kling 4.0 and other models. More: https://www.seedance2.net/help/can-claude-make-videos

## Guides

- [How to use Seedance in ChatGPT and Claude](https://www.seedance2.net/help/how-to-use-seedance-in-chatgpt-and-claude): model choice, setup, prompts, credit prices
- [Seedance 2.5 in Claude Code](https://www.seedance2.net/claude-code/seedance-2-5)
- [Seedance 2.5 in Claude](https://www.seedance2.net/claude/seedance-2-5)
- [Seedance 2.5 in ChatGPT](https://www.seedance2.net/chatgpt/seedance-2-5)
- [Seedance MCP server](https://www.seedance2.net/seedance-mcp)
- [Can Claude make videos?](https://www.seedance2.net/help/can-claude-make-videos)

## Install

**Claude Code**

Just the MCP server, one line:

```
claude mcp add --transport http seedance2 https://www.seedance2.net/mcp
```

Or the full plugin with skills:

```
/plugin marketplace add nereo-io/seedance2-plugin
/plugin install seedance2@seedance2-marketplace
/mcp
```

Pick `seedance2` in `/mcp` and sign in.

**Codex**

```
codex plugin marketplace add nereo-io/seedance2-plugin
codex plugin add seedance2@seedance2-marketplace
```

**Claude (web, desktop, mobile)**: Settings → Connectors → Add custom connector, name `Seedance 2`, URL `https://www.seedance2.net/mcp`, then Connect and sign in. Optional: upload [seedance2-skill.zip](https://www.seedance2.net/seedance2-skill.zip) under Settings → Capabilities → Skills.

**Any other MCP client** (ChatGPT, Cursor, Gemini, Grok, OpenClaw, Hermes): add the remote MCP server `https://www.seedance2.net/mcp` (Streamable HTTP, OAuth). Setup screens: https://www.seedance2.net/plugin

## Skills

| Skill | For |
| --- | --- |
| `seedance2` | Mixed requests, balance and plan, recent generations |
| `seedance2-generate-video` | One clip from text, a photo or references |
| `seedance2-animate-image` | Bring a photo to life, first frame kept exact |
| `seedance2-product-ad` | Product photo to short video ad |
| `seedance2-ugc-ad` | Creator-style talking-head or testimonial ad |
| `seedance2-storyboard` | Script, shot list and cost before rendering |
| `seedance2-short-drama` | Multi-shot story with recurring characters |
| `seedance2-setup` | Connect and make a first video |

## MCP tools

`list_models` (models, options, credit prices) · `generate_video` · `generate_image` · `get_task` · `upload_media` · `get_account`. Only `generate_video` and `generate_image` spend credits; failed generations are refunded automatically. Prices: https://www.seedance2.net/pricing

## Example prompts

- "Make a 5-second Seedance 2.5 clip of a matte black bottle on wet slate, slow push-in, soft studio light, 9:16."
- "Animate this photo with Seedance 2.0: wind in her hair, she looks at the camera, 6 seconds."
- "Plan a 30-second product video in four shots, tell me the cost, then render the first shot."

## Support

support@seedance.tv · https://www.seedance2.net/contact

Seedance models are developed by ByteDance. Seedance 2 (seedance2.net) is a separate service that runs them.
