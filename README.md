# Buzzy MCP — Agentic Canvas for Video Generation

**Create Long AI Films, Marketing Ads, Social Media Videos, and Short Drama with reusable AI workflows.**

Buzzy is an agentic canvas for video creation: a workspace for developing an idea into a complete video production, connecting scripts, characters, scenes, reference assets, generated clips, and assembly through reusable AI workflows.

The focus is the whole creative process. Image, video, and audio generation are building blocks within a connected production workflow. Plan the story, develop its visual world, produce scenes, and review the results through conversation.

[Install in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612) · [Add to Cursor](https://cursor.com/install-mcp?name=buzzy&config=eyJ1cmwiOiJodHRwczovL21jcC5idXp6eS5ub3cvbWNwIn0%3D) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522buzzy%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.buzzy.now%252Fmcp%2522%257D) · [Claude Code](#claude-code) · [Codex CLI](#codex-cli) · [Gemini CLI](#gemini-cli) · [Claude](#claude-web-and-desktop) · [Explore Buzzy](https://www.buzzy.now)

## Four core creative directions

| Direction | What you can develop |
| --- | --- |
| **Long AI Films** | Live-action-style or animated films across multiple scenes, from story and script to character references, storyboards, clips, and assembly |
| **Marketing Ads** | UGC-style ads and brand commercials developed from a product link, reference asset, or campaign brief |
| **Social Media Video** | Narrative, promotional, and creator-style videos shaped around an audience, message, and publishing format |
| **Short Drama** | Character-driven stories with scene-by-scene development, visual references, and structured production workflows |

## An agentic canvas for the whole production

### Build beyond a single clip

Long-form video needs a connected process: a developing story, character references, scenes with clear intent, and clips that belong together. Buzzy organizes these stages into guided creative workflows so you can develop the production step by step.

Long videos are assembled from scenes and clips. Individual generation duration depends on the selected model; long-form production does not mean a single generation request produces a complete long film.

### Reuse workflows, adapt the creative

A useful creative process should be repeatable. Buzzy emphasizes reusable AI workflows that carry a task through planning, reference creation, production, and review. Apply a workflow structure to another brief, product, or story, then adapt the creative decisions at each stage.

Reusing the production approach does not make new generations free. Available workflow and asset operations depend on the connected service; new generations can require credits, time, and approval.

### Review each creative stage

Review a story before producing its scenes. Refine a storyboard before generating clips. Revisit the creative direction as the project develops. The agentic canvas connects these decisions with project assets and the next production step.

## Example creative briefs

- **Long AI Film:** “Develop a five-minute science-fiction film from this idea. Start with the story and character references, then propose a scene-by-scene production plan for me to review.”
- **Marketing Ads:** “Develop a brand commercial from this product page. Start with the audience, selling points, and storyboard before generating footage.”
- **Social Media Video:** “Turn this concept into a social media video. Help me choose the format, structure the story, and review the production stages.”
- **Short Drama:** “Develop a short drama around these two characters. Start with the story arc, dialogue, and scene plan, then guide me through production.”
- **Reusable workflows:** “Use the same production workflow for a new product brief. Identify which creative decisions and reference assets need to change.”

These are starting briefs. Confirm the available workflow, output settings, production scope, and costs before generating. They do not guarantee a particular duration or automatic asset transfer between projects.

## Get started in ChatGPT

1. Open the [Buzzy plugin listing](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612).
2. Install the plugin and connect your Buzzy account.
3. Describe the film, ad, social video, or drama you want to create. Include your script, product link, or reference material.
4. Review the proposed creative workflow and production plan.
5. Approve the required generation settings, review each stage, and request refinements.

Availability depends on your ChatGPT plan, region, workspace settings, and Buzzy account. Generation costs and limits depend on the selected workflow, models, and plan.

## Connect through MCP

This repository introduces Buzzy's hosted MCP service. It does not contain the hosted server's source code; cloning it does not start a local server.

```text
Name: Buzzy
Endpoint: https://mcp.buzzy.now/mcp
Transport: Streamable HTTP
Authentication: Buzzy OAuth
```

### Claude Code

```bash
claude mcp add --transport http buzzy https://mcp.buzzy.now/mcp
```

Then run `/mcp` in Claude Code and sign in to Buzzy.

### Codex CLI

```bash
codex mcp add buzzy --url https://mcp.buzzy.now/mcp
```

### Gemini CLI

```bash
gemini mcp add --transport http buzzy https://mcp.buzzy.now/mcp
```

Then run `/mcp auth buzzy` in Gemini CLI and sign in to Buzzy.

### Cursor

[Add to Cursor](https://cursor.com/install-mcp?name=buzzy&config=eyJ1cmwiOiJodHRwczovL21jcC5idXp6eS5ub3cvbWNwIn0%3D), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "buzzy": { "url": "https://mcp.buzzy.now/mcp" }
  }
}
```

### VS Code

[Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522buzzy%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.buzzy.now%252Fmcp%2522%257D), or run:

```bash
code --add-mcp '{"name":"buzzy","type":"http","url":"https://mcp.buzzy.now/mcp"}'
```

### Claude (web and desktop)

Open [Settings > Connectors](https://claude.ai/customize/connectors), choose **Add custom connector**, paste `https://mcp.buzzy.now/mcp`, and sign in with Buzzy OAuth. Team and Enterprise owners add it from organization settings.

### Other MCP clients

Add `https://mcp.buzzy.now/mcp` as a remote Streamable HTTP server and complete Buzzy OAuth. Client formats and authentication support vary; test compatibility individually.

Do not commit credentials, tokens, cookies, or client secrets to a public repository.

## Agent skills

The [`skills/`](skills/) folder holds [Agent Skills](https://agentskills.io) that teach a coding or chat agent when to use a Buzzy workflow and how to start it over MCP. Each skill is a short entry point; the full production steps are loaded from the server at run time.

| Skill | Use it to make |
| --- | --- |
| [`ugc-ads`](skills/ugc-ads/SKILL.md) | A UGC-style TikTok, Reels, or Shorts product ad from a product link, photo, or description |
| [`ugc-unboxing`](skills/ugc-unboxing/SKILL.md) | A phone-style unboxing video: parcel, opening, reveal, first reaction |
| [`tvc-ads`](skills/tvc-ads/SKILL.md) | A polished studio brand commercial (TVC) from a product link, photo, or description |
| [`cinematic`](skills/cinematic/SKILL.md) | One live-action, film-look shot of 4 to 15 seconds |
| [`3d-cgi`](skills/3d-cgi/SKILL.md) | One 3D or CGI shot of 2 to 10 seconds |
| [`ai-story`](skills/ai-story/SKILL.md) | A multi-chapter live-action micro-film from a story idea or script |
| [`ai-animation`](skills/ai-animation/SKILL.md) | A multi-chapter animated short film from a story idea or script |
| [`micro-drama`](skills/micro-drama/SKILL.md) | A vertical short-drama series, episode by episode |
| [`faceless-reels`](skills/faceless-reels/SKILL.md) | A faceless voiceover reel or an on-screen host reel from a topic |
| [`katana`](skills/katana/SKILL.md) | A video that remixes a reference edit onto your subject, or edits your own footage to a brief |
| [`reference-remix`](skills/reference-remix/SKILL.md) | A new video that follows a reference edit's rhythm, motion, and look with your subject |
| [`motion-studio`](skills/motion-studio/SKILL.md) | A finished motion-graphics film from one ready-made template |
| [`highlight-shorts`](skills/highlight-shorts/SKILL.md) | Vertical highlight clips cut from a finished video you already have |
| [`genjutsu`](skills/genjutsu/SKILL.md) | One video where the person in a motion clip is replaced by a chosen adult character |
| [`interior-design-visualizer`](skills/interior-design-visualizer/SKILL.md) | A furnished interior render from a room type and style or a room photo |
| [`idea-to-game`](skills/idea-to-game/SKILL.md) | An original, playable Three.js / WebGL browser game from an idea, image, or gameplay video |
| [`astra-sports-commentary`](skills/astra-sports-commentary/SKILL.md) | A narrated sports highlight video from your own footage |

Install with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add Buzzy-Inc/buzzy_mcp --skill ugc-ads
```

Or install every skill:

```bash
npx skills add Buzzy-Inc/buzzy_mcp --skill '*'
```

You can also copy a folder such as `skills/ugc-ads/` into your agent's skills folder (for Claude Code, `~/.claude/skills/`). The skill needs the MCP connection above.

## Discover workflows and production tools

Use the connected server's current tool definitions as the source of truth.

| Tool | Role in production |
| --- | --- |
| `load_workflow` | Discover creative workflows and load their production instructions |
| `create_project` | Set up a project for a guided multi-step workflow |
| `list_model` | Discover models and their supported inputs and output settings |
| `quote_credits` | Read the estimated credit cost of a generation |
| `preview_generation` | Review generation parameters and obtain required confirmation |
| `generate_image`, `generate_video`, `generate_audio` | Produce approved visual and audio building blocks |
| `get_task` | Track an existing asynchronous generation and retrieve its result |

Follow the loaded workflow's project, reference, asset, and assembly instructions. Not every Buzzy website feature is necessarily exposed as a standalone MCP tool. Poll running tasks using their existing task IDs rather than submitting them again.

## Troubleshooting

- **Connection or sign-in issues:** complete Buzzy OAuth and verify the client's remote MCP support.
- **Unavailable workflow:** refresh workflow discovery and follow the returned instructions.
- **Unsupported setting:** refresh `list_model` and select parameters supported by the chosen model.
- **Insufficient credits:** review your Buzzy plan and balance before retrying.
- **Task still running:** continue checking the existing task with `get_task`.

For account help, use support options on the [Buzzy website](https://www.buzzy.now). Never post credentials in public GitHub issues.

## Privacy, terms, and license

Prompts, scripts, and reference assets may be sent to Buzzy and its processing providers as described in the applicable policies. Review the information you share and the permissions shown during connection.

- [Privacy policy](https://www.buzzy.now/privacy-policy)
- [Terms and conditions](https://www.buzzy.now/terms-and-conditions)
- [Repository documentation license](LICENSE.md)

The MIT license applies to original documentation in this repository. It does not license Buzzy's hosted implementation, proprietary canvas and workflow systems, trademarks, third-party models, or generated assets.
