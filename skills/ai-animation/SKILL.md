---
name: ai-animation
description: Make a longer animated story video, such as an animated short film or cartoon micro-film with several chapters, from a story idea or a finished script using the Buzzy MCP server. It writes the script, makes character sheets, background images, and storyboard frames in one animation style, then turns each segment into a clip and merges them into one film. Use when the user asks for a long animation, an animated short, a cartoon story, an anime-style short film, an animated music or bedtime story, storyboard-to-animation, or an animated video from 15 seconds to several minutes. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: ai-animation
---

# AI Animation Videos with Buzzy MCP

Turn a story idea or script into an animated short film. The workflow writes the script, designs the characters and backgrounds in one animation style, plans each chapter, generates the clips, and merges them into one video.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a 1-minute animated short about a paper boat that sails to the sea"
- "Turn this bedtime story into a cartoon video for kids"
- "I want an anime-style short film about a girl who can talk to clouds"
- "Animate this script as a 3-chapter story"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Live-action story instead of animation | `ai-story` |
| One short 3D or CGI shot, 10 seconds or less | `3d-cgi` |
| Short vertical drama series with episodes | `micro-drama` |
| Faceless narrated video for Reels or Shorts | `faceless-reels` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run. A longer film has more segments, so it needs more generations.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "ai-animation"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, style choice, model choice, script writing, image and video generation, and the final merge.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same film.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Creative direction | 2 short questions about this story, for example pacing and camera tension, or the light and color of the climax. Each has a recommended answer. |
| Style | A look picked from Buzzy's animation style library, the user's own style image, or no style image. |
| Video model and specs | Aspect ratio, total duration (15s, 15–30s, 30s–1min, or a typed total such as 3 minutes), and video model. |
| Script | A full script with chapters, shots, and dialogue, shown in chat. The user can ask for changes before any image is made. |
| Characters and backgrounds | A character sheet for each main character and an image for each location, in the chosen style. The user can regenerate them or upload their own. |
| Storyboard | One storyboard frame per chapter. Optional. |
| Video prompts | The shot-by-shot prompt for each segment, shown in chat before any clip is made. |
| Clips and final film | One clip per segment, then one merged film, with or without background music. |

The user can bring their own script, character art, or backgrounds, skip the storyboard, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- The story in a few sentences: who, what they want, what goes wrong, how it ends
- The total length and platform (for example, "1 minute, 9:16 for TikTok")
- The audience and tone (kids, family, teen, adult; cozy, funny, epic)
- Optional: a finished script, character drawings, a style reference image, and the language for dialogue

## Example prompts

```text
Make a 1-minute animated short about a paper boat that sails from a rain
gutter to the sea. Warm, hand-drawn feel, 16:9, no dialogue.
```

```text
Turn this bedtime story (pasted below) into a 30-second cartoon for
kids aged 4-6. 9:16, gentle narration in English.
```

```text
An anime-style short film, about 3 minutes, about a girl who can talk to
clouds and has to stop a storm from reaching her village.
```

## Connect

**Claude Code**

```bash
claude mcp add --transport http buzzy https://mcp.buzzy.now/mcp
```

Then run `/mcp` in Claude Code and sign in to Buzzy.

**Codex CLI**

```bash
codex mcp add buzzy --url https://mcp.buzzy.now/mcp
```

**ChatGPT:** install the [Buzzy plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612).

**Other MCP clients:** add `https://mcp.buzzy.now/mcp` as a remote Streamable HTTP server and complete OAuth.

## Troubleshooting

- **401 or sign-in prompt:** finish Buzzy OAuth in the client, then retry the tool call.
- **`ai-animation` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
