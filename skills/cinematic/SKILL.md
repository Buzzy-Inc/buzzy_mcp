---
name: cinematic
description: Make a short single-shot cinematic video clip (4 to 15 seconds) with a live-action film look from a text idea or reference image using the Buzzy MCP server. Covers movie scenes, film-look shots, Hollywood-style moments, dramatic lighting, shallow depth of field, lens flare, anamorphic and letterbox framing, noir, epic wide shots, and Steadicam, dolly, or crane camera moves. Use when the user asks for a cinematic clip, a movie-quality shot, a film trailer moment, a "make it cinematic" video, or one dramatic live-action scene for social media. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: cinematic
---

# Cinematic Clips with Buzzy MCP

Turn an idea into one live-action shot that looks like it came from a film, 4 to 15 seconds long. The workflow plans the mood, light, color, camera move, and sound before it makes the clip.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a cinematic shot of a woman walking through neon rain at night"
- "I want a movie-trailer moment: a lone rider on a ridge at sunrise"
- "Turn this photo into an 8-second film-look clip with a slow dolly in"
- "Make it cinematic: noir detective lighting a cigarette in an office"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Rendered 3D or CGI look instead of live action | `3d-cgi` |
| Live-action story longer than 15 seconds, with several chapters | `ai-story` |
| Animated story with several chapters | `ai-animation` |
| Polished studio brand commercial (TVC) | `tvc-ads` |
| Short vertical drama series | `micro-drama` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "cinematic"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, model choice, reference uploads, generation, and the optional music merge.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_video` returns a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same clip.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Creative direction | 2 short questions about this shot, for example the mood or genre and how the first seconds hook the viewer. Each has a recommended answer. |
| Video model and specs | Video model, then aspect ratio and duration (4s, 8s, 10s, or 15s; 8s by default). |
| References | Optional images for the style or mood board, the character, and the location, plus an optional motion reference video. |
| Cinematic prompt | The full shot description: action, camera move, lighting, color grade, and sound. The user reads it in chat and can edit it before any video is made. |
| Clip | One cinematic clip from the approved prompt. |
| Music | Optional background music merged onto the clip. |

The user can bring their own prompt or references, ask to go straight to the clip, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- Who or what is in the shot and what happens, in one or two sentences
- The mood or genre (thriller, romance, epic, noir, and so on)
- The platform and length (for example, "YouTube, 16:9, 10 seconds")
- Optional: a character photo, a location photo, a mood-board image, or a short motion reference video

## Example prompts

```text
Make a cinematic clip of a lone rider on a ridge at sunrise, wind in the
grass, slow crane up to reveal the valley. 16:9, 10 seconds, epic.
```

```text
Noir detective in a 1940s office lights a cigarette as rain hits the
window. Hard side light, blinds shadows, 8 seconds.
```

```text
Use this photo of me. Make a 9:16 film-look shot of me walking through
neon rain in Tokyo at night. Skip the questions and start.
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
- **`cinematic` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
- **User wants more than 15 seconds:** offer `ai-story` instead, or keep the clip at 15 seconds or less.
