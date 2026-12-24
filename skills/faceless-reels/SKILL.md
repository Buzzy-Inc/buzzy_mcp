---
name: faceless-reels
description: Make a faceless short video or a talking-host reel (Instagram Reels, TikTok, YouTube Shorts, Douyin) from a topic, a one-line idea, or a reference video using the Buzzy MCP server. Buzzy writes the script, sets the look, generates the clips, and merges them into one video with optional background music. Choose no person on screen (voiceover over visuals) or an on-screen host who walks and talks to the camera. Use when the user asks for a faceless reel, faceless YouTube or TikTok video, explainer short, voiceover video, talking-head or presenter reel, or wants to turn a topic or an existing video's subject into a short. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: faceless-reels
---

# Faceless Reels with Buzzy MCP

Turn a topic into a short social video. Two formats are available: a faceless reel, where narration plays over generated visuals and no one appears on camera, or a host reel, where one consistent presenter holds the phone selfie-style and talks to the camera while walking through the scene they describe.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a faceless TikTok about why the Roman Empire fell"
- "Turn this topic into a 30-second Instagram Reel with voiceover"
- "I want a presenter reel where a host walks through ancient Kyoto and explains it"
- "Here's a video. Pull a topic out of it and make a new short about it"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Product ad with a creator on camera | `ugc-ads` |
| Polished studio brand commercial (TVC) | `tvc-ads` |
| Multi-episode scripted drama | `micro-drama` |
| Longer live-action story film | `ai-story` |
| Cut highlights from a film you already have | `highlight-shorts` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "faceless-reels"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, style and model choice, uploads, generation, and `merge_videos`.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and clip duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same video.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Format | Two opening choices: what kind of video this is, and whether a host appears on screen. Always asked unless the request already makes both clear. |
| Direction | Optional questions to pin down angle and production plan. Skipped if the user asks to start right away. |
| Topic | Taken from the request, or suggested from an uploaded video's subject. The uploaded video is only a topic source. New footage is generated. |
| Look | Faceless: a style from Buzzy's style library or the user's own style image. Host: a photoreal look. |
| Video model and specs | Video model, then aspect ratio, resolution, and length (0–30s, 30–60s, or 60–90s). |
| Hook (host reels) | 3 candidate opening lines to pick from. |
| Script | The full narration script, printed in chat. The user can edit it or bring their own. |
| Storyboard (faceless) | Optional shot-per-section storyboard and scene breakdowns. |
| Host (host reels) | A generated presenter portrait, or the user's own photo. The same person is kept in every clip. |
| Clips and final video | One clip per script section, then a merged final video with or without background music. |

Users can skip optional steps, bring their own script, style image, or host photo, jump ahead to the final video, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- A topic plus the intent to make a video (a bare question is answered as a question, not a video)
- Whether they want a person on screen or not
- The platform and length (for example, "TikTok, under 30 seconds")
- Optional: a style reference image, their own script, a host photo they have the right to use, or a video to pull the topic from

If the user supplies a photo of a real person as the host, they need that person's consent. Do not use this to impersonate a celebrity or public figure.

## Example prompts

```text
Make a faceless reel about how coffee spread from Ethiopia to the world.
Vertical, about 30 seconds, documentary tone.
```

```text
Make a host reel: a presenter walks through a 1920s Paris street and
explains why cafés became so important. 60 seconds, English.
```

```text
Here's a cooking video I liked. Suggest a few topics based on what it's
about and make a new faceless short on the one I pick.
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
- **`faceless-reels` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
