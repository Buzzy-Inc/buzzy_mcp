---
name: ai-story
description: Make a longer live-action story video, such as a micro-film or short film with several chapters, from a story idea or a finished script using the Buzzy MCP server. It writes the script, makes character sheets, location images, and storyboard frames, then turns each segment into a clip and merges them into one film. Use when the user asks for a long video, a micro-film, an AI short film, a cinematic story, storyboard-to-video, script-to-video, or a live-action story from 15 seconds to several minutes. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: ai-story
---

# AI Story Videos with Buzzy MCP

Turn a story idea or script into a live-action micro-film. The workflow writes the script, designs the characters and locations, plans each chapter, generates the clips, and merges them into one video.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a 1-minute short film about a lighthouse keeper who finds a message in a bottle"
- "Turn this script into a live-action micro-film"
- "I want a 3-minute cinematic story about two strangers stuck in an elevator"
- "Make a long video from this storyboard"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Animated or cartoon story instead of live action | `ai-animation` |
| One film-look shot, 15 seconds or less | `cinematic` |
| Short vertical drama series with episodes | `micro-drama` |
| Faceless narrated video for Reels or Shorts | `faceless-reels` |
| Product ad told as a story | `tvc-ads` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run. A longer film has more segments, so it needs more generations.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "ai-story"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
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
| Style | A look picked from Buzzy's film style library, the user's own style image, or no style image. |
| Video model and specs | Aspect ratio, total duration (15s, 15–30s, 30s–1min, or a typed total such as 3 minutes), and video model. |
| Script | A full script with chapters, shots, and dialogue, shown in chat. The user can ask for changes before any image is made. |
| Characters and locations | A character sheet for each main character and an image for each location. The user can regenerate them or upload their own. |
| Storyboard | One storyboard frame per chapter. Optional. |
| Video prompts | The shot-by-shot prompt for each segment, shown in chat before any clip is made. |
| Clips and final film | One clip per segment, then one merged film, with or without background music. |

The user can bring their own script, character photos, or location photos, skip the storyboard, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- The story in a few sentences: who, what they want, what goes wrong, how it ends
- The total length and platform (for example, "1 minute, 16:9 for YouTube")
- The tone or genre (drama, thriller, romance, comedy)
- Optional: a finished script, photos for the characters or locations, and the language for dialogue

## Example prompts

```text
Make a 1-minute live-action short film: a lighthouse keeper finds a
message in a bottle from his younger self. Quiet, melancholy, 16:9.
```

```text
Here's my script (pasted below). Turn it into a micro-film, 9:16,
about 30 seconds, English dialogue. Use this photo for the lead actor.
```

```text
A 3-minute thriller about two strangers stuck in an elevator during a
blackout. One of them is lying about who they are.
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
- **`ai-story` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
