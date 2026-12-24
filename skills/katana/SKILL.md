---
name: katana
description: Edit your own footage into a finished video, or remix a reference edit onto your own subject, using the Buzzy MCP server. Katana copies a reference video's editing rhythm, camera and subject motion, transitions, visual style, on-screen text, and soundtrack feel, then rebuilds it with your photos or clips. It can also start from a built-in preset edit, so no reference upload is needed. Use when the user asks to "remix this edit", "make a video like this one", "copy this edit style with my photos", "recreate this TikTok edit", "make a sigma / fit-check / car / perfume style edit", "edit my footage into a montage", or runs /katana. Not for analysis alone, a single subject swap, or ad variants. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: katana
---

# Katana: Video Edits and Reference Remixes with Buzzy MCP

Turn a reference edit and your own subject into a new finished video. Katana studies the reference shot by shot (cuts, pacing, camera and subject motion, transitions, color, on-screen text, and music), then rebuilds that edit with your photos or footage. It can also edit footage you supply to a written brief, or start from a built-in preset edit when you have no reference.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a video like this one, but with my photos: <reference video URL>"
- "Remix this car edit with pictures of my car"
- "Edit these clips of me at the gym into a hype montage"
- "Use a perfume-commercial style preset with my product photo"
- "/katana" (lists the built-in presets)

Buzzy has two reference-remix workflows that make the same kind of video. Katana is tuned for Claude-based agents such as Claude Code. If the agent is Codex, use `reference-remix` instead. Katana also handles edits of your own footage to a brief.

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Same reference remix, run from Codex | `reference-remix` |
| Finished motion-graphics film from one fixed template | `motion-studio` |
| Replace the person in a dance or motion clip with a character | `genjutsu` |
| Cut one long finished film into vertical Shorts or Reels | `highlight-shorts` |
| Single cinematic shot, no reference edit | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.
3. The user has the rights to use the footage, photos, and music they supply. The reference edit is used as a style guide.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "katana"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, media uploads, model choice, generation, and editing. Editing and rendering run in Buzzy's project sandbox, using the sandbox tools the workflow names.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same edit.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.
- **Analysis only means analysis only.** If the user only asks what is in a video, describe it. Do not start paid generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Task and inputs | The route: remix a reference, start from a preset, or edit the user's own footage. Media the user attached is uploaded once and reused. |
| Reference breakdown | The reference is read frame by frame: cuts, timing, motion, transitions, look, on-screen text, and sound. |
| Plan | Which shots reuse the user's material and which need new generated stills or clips. |
| Spend check | A count of the images and videos the plan needs and the models it will use. Each paid job is still previewed and confirmed. |
| Stills and clips | Generated frames and clips for the gaps, each checked against its shot before use. |
| Text, music, and motion | On-screen wording, a recorded soundtrack, and motion graphics on the edit's timeline. Narration only if the user asks and picks a voice. |
| Final video | The assembled, checked film as a download link. |

Users can give their own photos, clips, or a soundtrack, keep parts of the reference fixed, or ask for revisions after the first cut. The workflow keeps work that already passed and redoes only what changed.

## Good inputs

Encourage the user to give:

- A reference video (URL or upload), or a preset name, or a written brief. Presets cover people and fashion edits, cars, products, stylised looks, and motion graphics. Let the workflow list the current ones.
- One to five clear photos of the subject (a person, car, product, or place), or their own clips
- What should stay the same as the reference and what should change
- Optional: on-screen text, a soundtrack they have rights to, and the target platform

## Example prompts

```text
Make a video like this one with my photos: https://www.tiktok.com/@example/video/EXAMPLE
Keep the cut timing and the text style. Use my car instead of theirs.
```

```text
/katana
Show me the presets for fashion edits, then use my three outfit photos.
```

```text
Here are four clips from my boxing training. Edit them into a 20-second
black-and-white montage that cuts on the beat.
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
- **`katana` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Unknown preset:** let the workflow list the current presets and pick from that list.
- **Reference video won't load:** ask the user for a public link or to upload the file.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
