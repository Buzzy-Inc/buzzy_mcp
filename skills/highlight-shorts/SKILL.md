---
name: highlight-shorts
description: Cut a finished long video into vertical 9:16 highlight clips for YouTube Shorts, Instagram Reels, and TikTok using the Buzzy MCP server. Buzzy reads the video, suggests highlight angles, ranks the best moments with timestamps, and cuts each approved moment into a vertical clip. Use when the user asks to turn a long video into Shorts, clip a podcast, interview, talk, webinar, or vlog into Reels, find the best moments in a video, make highlight clips, or repurpose long-form content into short vertical videos. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: highlight-shorts
---

# Highlight Shorts with Buzzy MCP

Turn one finished video into a set of short vertical highlight clips. Buzzy finds the strongest moments, shows them as a ranked list of time ranges, and cuts the ones the user approves into 9:16 clips for YouTube Shorts, Instagram Reels, and TikTok.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as steps change.

## When to use

- "Cut this podcast episode into 3 Shorts: <video URL>"
- "Find the best moments in my webinar recording and make Reels"
- "Turn this 20-minute interview into vertical TikTok clips"
- "Make highlight clips from this vlog for people new to the channel"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Make a new faceless social video from a topic or script | `faceless-reels` |
| Product video ad from a product link or photo | `ugc-ads` or `tvc-ads` |
| Generate a single new cinematic shot | `cinematic` |

This workflow only cuts footage the user already has. It does not generate new video.

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account and a finished video, as an upload or a link to the video file.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "highlight-shorts"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, video upload, analysis, ranking, and cutting.

### Rules to keep even before the workflow loads

- **Reuse the source video.** If the user already shared a video file or link, use it. Do not ask them to upload it again. A local file goes through `upload_file` and `confirm_file_upload`. A link the server cannot reach goes through `upload_resource`.
- **Cut only confirmed moments.** Clips come only from the ranked time ranges the user approved or the ranges the user gave. Never invent or round timestamps.
- **One project per run.** Reuse the project ID from `create_project` for every later call in the same set of clips.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Source video | The finished video to cut, uploaded or linked. |
| Clip count | At most three clips, or more than three. The user can also name an exact number. |
| Direction | 3 highlight angles written for this video (for example, by audience, platform, or theme). Skipped when the user already said who the clips are for and what to focus on. |
| Highlight windows | A ranked table of moments with start and end times, a title, the hook line, and why each moment works. The user approves, revises, or changes the direction. |
| Clips | One vertical 9:16 clip (1080x1920) per approved moment, up to 60 seconds each, with the original audio. Each clip comes with its title, time range, and link. The user can accept, recut, or pick different moments. |

Users can bring their own time ranges, jump straight to cutting, or go back and change the clip count, direction, or moments. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- The finished video, as a file or a direct link to the video
- How many clips they want and the target platform
- Who the clips are for and what to focus on (for example, "the funniest moments", "the three main tips")
- Optional: exact time ranges, if they already know which moments to cut

Ranking works from what is said in the video. For footage with little or no speech, the user may need to give the time ranges.

## Example prompts

```text
Cut this podcast into Shorts: https://www.example.com/episode-12.mp4
At most three clips, for people who have never heard the show.
```

```text
Here's my 40-minute webinar recording. Make 5 vertical clips for
LinkedIn and Reels, one per key tip.
```

```text
Cut these moments from my vlog into 9:16 clips:
01:12-01:40, 05:03-05:30, 12:45-13:20.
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
- **`highlight-shorts` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **No highlights found:** try another direction, or give the time ranges to cut directly. This is common for footage with little speech.
- **Video can't be read:** share a direct link to the video file, or upload the file instead of a page link.
