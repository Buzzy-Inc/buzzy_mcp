---
name: genjutsu
description: Put a different character into a motion video (character swap, character replacement, AI dance video, motion transfer) using the Buzzy MCP server. Give Buzzy a reference clip of someone dancing or moving and a character image, and it returns one video of that character performing the same motion. The character can be an uploaded image or a new adult character built step by step. Use when the user asks for a character swap in a video, replacing the person in a dance clip, making a character do a TikTok dance, motion transfer from a video onto an image, or continuing a Genjutsu run. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: genjutsu
---

# Genjutsu: Character Swap with Buzzy MCP

Take a motion reference video, such as a dance, a walk, or a gesture clip, and replace the person in it with a chosen character. The result is one single-shot video of that character performing the same motion.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## Rights and consent

- The user must have the rights to use both the motion reference video and the character image.
- The character must be an adult (18+). The workflow rejects minors and childlike characters.
- Do not use this to impersonate a real person, a celebrity, or a public figure without their consent. The workflow does not create celebrity or public-figure likenesses.

## When to use

- "Swap the dancer in this clip with my character"
- "Make this anime-style character do the dance from this TikTok video"
- "Replace the person in this walking video with a new character, a woman in her 30s with red hair"
- "Put my character into this motion clip"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Product ad with a creator on camera | `ugc-ads` |
| Talking presenter or faceless explainer reel | `faceless-reels` |
| New video that follows a reference video's editing and style | `reference-remix` |
| Multi-shot story with a storyboard | `ai-story` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "genjutsu"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, uploads (`upload_resource`, or `upload_file` then `confirm_file_upload` for local files), generation, and `merge_videos`.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Use only the aspect ratios and resolutions the workflow offers from `list_model`. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same video.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Motion video | The user's own clip, or one picked from Buzzy's motion library. Clips must be at least 4 seconds. Clips longer than about 30 seconds are trimmed to the first 30 seconds. |
| Character | The user's own character image, or a new adult character built from choices: type, hairstyle, build, then appearance (ethnicity, gender, age, hair and skin color) and framing. The user picks a candidate or asks for another. |
| Video settings | Aspect ratio (16:9, 4:3, 1:1, 3:4, or 9:16, defaulting to the one closest to the motion clip) and resolution. Length follows the motion clip. |
| Final video | One video of the character performing the motion. Longer clips are generated in parts and joined automatically. |

Users can bring their own character image, swap the motion clip or character later, or revise a setting. The workflow only redoes the steps that depend on the change.

## Good inputs

Encourage the user to give:

- A motion video they have the right to use, 4 to 30 seconds, with one clearly visible person and full-body movement
- A character image they have the right to use, showing one adult, ideally full body
- Or a short description of the adult character to create
- Optional: the aspect ratio they want and any style notes

## Example prompts

```text
Here's a 12-second dance clip I filmed and my original character art.
Swap the dancer for my character. Vertical 9:16.
```

```text
Use a dance from your motion library. Create a new character for it:
a man in his 40s, short grey hair, athletic build.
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
- **`genjutsu` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Motion video rejected:** use a clip that is at least 4 seconds long and reachable by URL or upload.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
