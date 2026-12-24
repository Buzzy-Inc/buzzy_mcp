---
name: interior-design-visualizer
description: Make photorealistic interior design renderings and an optional walkthrough video from a room description or a photo of an existing room using the Buzzy MCP server. Furnish an empty room, redesign a space in a new decor style, or preview a renovation. Use when the user asks for an interior design render, room redesign, "furnish this room", empty room staging, virtual staging, home makeover preview, decor style ideas (Japandi, Scandinavian, industrial, minimalist), or drops a room photo and asks for a design. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: interior-design-visualizer
---

# Interior Design Visualizer with Buzzy MCP

Turn a room into a furnished, photorealistic interior design: pick a room type and a decor style, start from an empty room or a photo of a real one, and get a wide-angle rendering with matched furniture and lighting. A short camera walkthrough video of the finished room is optional.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Design this room in Japandi style" (with a room photo)
- "Furnish this empty apartment living room, warm Scandinavian"
- "Show me what my home office would look like as an industrial loft"
- "Make an interior render of a bohemian sunroom and a short walkthrough video"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Brand commercial for a furniture or decor product | `tvc-ads` |
| Creator-style video of someone using a furniture or decor product | `ugc-ads` |
| 3D render clip of one furniture piece or decor object | `3d-cgi` |
| One film-look shot of a room, with no design steps | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "interior-design-visualizer"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, room photo upload, model choice, and generation.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same design.
- **Reuse the room photo.** If the user already shared a room photo or link, use it. Do not ask them to upload it again. A local file goes through `upload_file` and `confirm_file_upload`. A link the server cannot reach goes through `upload_resource`.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Room and style | Room type (for example, living room, bedroom, home office) and decor style (for example, contemporary minimalist, warm Scandinavian, industrial loft). Asked only for what the user has not said. |
| Image settings | Aspect ratio (16:9 when the model offers it) and resolution. |
| Base room | Either the user's room photo, or a generated empty room with the right architecture. The user can adjust the space or regenerate it. Users without a photo can also skip straight to the furnished design. |
| Furnished design | A photorealistic furnished interior with matched furniture, materials, and lighting. The user can change the style and regenerate, or stop here. |
| Showcase video | Optional. A short camera walkthrough of the furnished room (for example, a slow orbit or pan), with resolution, aspect ratio, and duration chosen first. The user can change the camera movement and regenerate. |

Users can skip steps, bring their own room photo or finished design, jump ahead ("just furnish it"), or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- The room type and the decor style they want
- A clear, wide photo of the room, if they want their real space redesigned
- Anything that must stay or change (for example, "keep the windows", "add a reading corner")
- Whether they also want a walkthrough video

## Example prompts

```text
Here's a photo of my empty living room. Furnish it in Japandi style:
light oak, low sofa, linen, warm evening light.
```

```text
Design a warm Scandinavian bedroom from scratch, 16:9.
Then make a 5-second walkthrough video.
```

```text
Redesign this home office as an industrial loft. Just furnish it,
skip the questions.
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
- **`interior-design-visualizer` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
