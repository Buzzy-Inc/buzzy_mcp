---
name: 3d-cgi
description: Make a short single-shot 3D CGI video clip (2 to 10 seconds) from a text idea or reference image using the Buzzy MCP server. Covers 3D animation, CGI product shots, photorealistic 3D renders, stylized cartoon 3D, claymation, low-poly, isometric, voxel, and wireframe looks, plus a Blender, Unreal Engine, or Octane render look. Use when the user asks for a 3D clip, a CGI shot, a rendered product animation, a "make it look 3D" video, ray-traced or volumetric lighting, or a short computer-generated loop for social media. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: 3d-cgi
---

# 3D CGI Clips with Buzzy MCP

Turn an idea into one rendered-looking 3D shot, 2 to 10 seconds long. The look can range from photoreal product render to soft stylized cartoon, claymation, low-poly, isometric, voxel, or neon wireframe.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a 3D CGI shot of a perfume bottle rising out of water"
- "Turn this product photo into a 4-second 3D render loop"
- "A cute stylized 3D fox waking up in a mossy forest, 8 seconds"
- "Make it look like a Blender render: low-poly island at sunset"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Live-action, film-look single shot | `cinematic` |
| Animated story longer than 10 seconds, with several chapters | `ai-animation` |
| Live-action story longer than 10 seconds | `ai-story` |
| Polished studio brand commercial (TVC) | `tvc-ads` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "3d-cgi"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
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
| Creative direction | 2 short questions about this shot, for example the render style and how the first seconds hook the viewer. Each has a recommended answer. |
| Video model and specs | Video model, then aspect ratio and duration (2s, 4s, 6s, 8s, or 10s; 4s by default). |
| References | Optional images for the style, the product or character, and the scene, plus an optional motion reference video. |
| CGI prompt | The full shot description: subject, materials, lighting, camera move, and render style. The user reads it in chat and can edit it before any video is made. |
| Clip | One 3D clip from the approved prompt. |
| Music | Optional background music merged onto the clip. |

The user can bring their own prompt or references, ask to go straight to the clip, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- The subject and what happens in the shot, in one or two sentences
- The look they want (photoreal, stylized cartoon, clay, low-poly, and so on)
- The platform and length (for example, "Reels, 9:16, 6 seconds")
- Optional: a product photo, a style reference image, or a short motion reference video

## Example prompts

```text
Make a 3D CGI clip of a glass perfume bottle rising out of dark water,
caustic light on the glass, slow orbit. 16:9, 8 seconds.
```

```text
Here's our sneaker photo. Make a 4-second photoreal 3D render where it
spins on a pedestal and breaks into floating parts, then snaps back.
```

```text
A claymation-style 3D snail racing a raindrop down a window. 9:16,
6 seconds, playful. Skip the questions and start.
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
- **`3d-cgi` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
- **User wants more than 10 seconds:** offer `ai-animation` or `ai-story` instead, or keep the clip at 10 seconds or less.
