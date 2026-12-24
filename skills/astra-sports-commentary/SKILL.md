---
name: astra-sports-commentary
description: Turn your own sports footage into a finished commentary video using the Buzzy MCP server. The workflow analyzes the match video, identifies the sport and the key plays, picks the strongest highlights, writes factual commentary, and renders a cut with narration, synced subtitles, slow motion, freeze frames, spotlights that follow the key player, movement arrows, and motion graphics. Use when the user asks for a sports commentary video, a match breakdown video, a game highlight video with narration, a tactical analysis video, a football, basketball, or tennis highlight edit, or "add commentary to my game footage". The user must own or have rights to the footage. Requires an agent host that can run the workflow's analysis step, and the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: astra-sports-commentary
---

# Sports Commentary Videos with Buzzy MCP

Turn real match footage into a narrated highlight video. The workflow watches your footage, works out the sport and what actually happened, chooses the best plays, and writes commentary based only on what the video shows. It then cuts the highlights and adds slow motion at the key moments, a spotlight that follows the featured player while the rest of the scene dims, arrows that trace player or ball movement, motion graphics, voice narration, and subtitles.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a commentary video from this football match footage"
- "Turn my son's basketball game into a narrated highlight video"
- "Break down this tennis rally with slow motion and arrows"
- "Make a 90-second tactical analysis video of this clip, with Spanish narration"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Cut one long finished film into vertical Shorts or Reels, no commentary | `highlight-shorts` |
| Remix your clips to match a reference edit | `katana` or `reference-remix` |
| Faceless narrated short from a topic or script | `faceless-reels` |
| Sports-style motion-graphics promo from a template | `motion-studio` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Narration generation costs credits and needs approval before it runs.
3. The user supplies the actual match footage and owns it or has the rights to use it. A style reference video alone is not enough. The workflow never invents plays that are not in the footage.
4. The agent host must be able to run the workflow's analysis step, which needs the host to view video frames directly. The workflow checks this at the start and tells you if your host is not supported.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "astra-sports-commentary"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives. Read only the files needed for the current stage.
3. Let the workflow drive the order of tool calls, including `create_project`, the footage upload, narration, and rendering. Editing and rendering run in Buzzy's project sandbox, using the sandbox tools the workflow names.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every narration or other generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_audio` returns a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick the audio model and voice only from what `list_model` and the workflow's voice list return. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same video.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.
- **Upload through Buzzy.** Send footage with `upload_resource`, or `upload_file` then `confirm_file_upload` for a local file. Do not ask the user to inspect the video themselves.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Footage | The match video is uploaded to the Buzzy project. Style references are optional. |
| Analysis | The sport, the visible events, and the highlights the workflow chose, with timestamps. The workflow picks highlights itself. |
| Language and script | The narration language (asked once if not given), then the full commentary script and how source clips map to the final timeline. |
| Opening preview | A short rendered preview of the first seconds, checked for the opening effects before any paid narration. |
| Narration | The audio model and voice, then a generation preview to confirm. |
| Final video | The finished MP4 with narration, synced subtitles, and effects, as a download link. Default is a 60 to 90 second 16:9 highlight. |

If the user says the effects are not strong enough, the workflow treats it as a failed review and redoes the affected layers, keeping work that already passed.

## Good inputs

Encourage the user to give:

- The match footage itself (a file or a link Buzzy can upload), and confirmation that they have the rights to it
- The narration language and subtitle language
- The target length and aspect ratio if not 60 to 90 seconds at 16:9
- Optional: a style reference video, and the team or player to focus on

## Example prompts

```text
Here's the full first half of our Sunday league match. Make a 90-second
commentary video in English with slow motion on the goals.
```

```text
Make a tactical breakdown of this basketball possession. Follow the point guard
with a spotlight and draw the passing lanes. Narration in Chinese.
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
- **`astra-sports-commentary` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Host not supported:** the workflow says so at the script step. Switch to a supported agent host and resume the same project.
- **Footage won't upload:** use the Buzzy upload flow or give a public link. A chat attachment link alone may not reach Buzzy.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
