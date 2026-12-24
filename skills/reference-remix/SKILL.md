---
name: reference-remix
description: Remix a reference video onto your own subject using the Buzzy MCP server. Reference Remix studies a reference edit's rhythm, subject and camera motion, transitions, visual style, on-screen text, and soundtrack, then makes a new video with your photos as stills or as references for new moving shots. It can start from a built-in preset reference, so no upload is needed. Use when the user asks to "remix this video", "make a video like this one with my photos", "copy this edit", "recreate this TikTok or Reels edit", "match this video's style and pacing", or runs /reference-remix. Also supports analysis-only requests, previews, and revisions. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: reference-remix
---

# Reference Remix with Buzzy MCP

Make a new video that follows a reference edit, with your subject in it. The workflow reads the reference for its cut rhythm, key actions, camera and subject motion, transitions, look, on-screen text, and sound. It then reuses your photos where they fit, generates the missing shots, and recreates the editing effects in post.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a video like this one with my photos: <reference video URL>"
- "Analyze this edit's rhythm and transitions, then remake it with my product"
- "Recreate this Reels edit with my dog as the star"
- "/reference-remix" (lists the built-in presets)
- "Just break down this reference, don't make anything yet"

Buzzy has two reference-remix workflows that make the same kind of video. Reference Remix is tuned for Codex-based agents such as Codex CLI. If the agent is Claude Code, use `katana` instead. To edit your own footage to a brief with no reference, use `katana`.

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Same reference remix, run from Claude Code, or edit your own footage to a brief | `katana` |
| Finished motion-graphics film from one fixed template | `motion-studio` |
| Replace the person in a dance or motion clip with a character | `genjutsu` |
| Cut one long finished film into vertical Shorts or Reels | `highlight-shorts` |
| Single cinematic shot, no reference edit | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.
3. The user has the rights to use the photos, clips, and music they supply. The reference soundtrack is used only as a style guide unless the user says they can reuse it.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "reference-remix"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, media uploads, model choice, generation, and editing. Editing, rendering, and checks run in Buzzy's project sandbox, using the sandbox tools the workflow names.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image, video, or audio generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image`, `generate_video`, and `generate_audio` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same remix.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.
- **Analysis only means analysis only.** If the user only asks for a breakdown, stop after the breakdown.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Inputs | The reference (the user's own, or a preset the user or workflow picks) and the subject photos. Missing or broken media is requested by name. |
| Reference breakdown | Timed notes on the reference: which parts are graphics, which are moving footage, and which actions and sound cues matter. Analysis-only requests stop here. |
| Gaps and jobs | Which shots reuse the user's photos and which need new stills, clips, or original music. Each paid job is previewed and confirmed one at a time. |
| Edit | The cut is built on the reference's timing, with key actions at the reference's speed and picture cues matched to the music. |
| Final video | A checked video as a download link, labelled as a complete film, an approximate film, or a preview. Any differences from the reference are listed. |

Users can lock parts of the reference, supply their own soundtrack, ask for silence, ask for a preview only, or request revisions. Revisions fix the affected shot and keep accepted work.

## Good inputs

Encourage the user to give:

- A reference video (URL or upload), or a preset name, or a brief so the workflow can pick a matching preset. Presets cover people and fashion edits, cars, products, stylised looks, and motion graphics. Let the workflow list the current ones.
- Clear photos of the subject (a person, product, pet, car, or place)
- What must match the reference and what can change
- Optional: a soundtrack they have rights to, on-screen text, and the target platform

## Example prompts

```text
Make a video like this one using my photos: https://www.instagram.com/reel/EXAMPLE
Keep the transitions and the beat drops. My sneakers replace their product.
```

```text
/reference-remix
I want a moody black-and-white portrait edit. Pick a preset that fits and use my two photos.
```

```text
Break down this reference edit for me: cut timing, transitions, text, and music.
Don't generate anything yet.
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
- **`reference-remix` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Unknown preset:** let the workflow list the current presets and pick from that list.
- **Reference video won't load:** ask the user for a public link or to upload the file.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
