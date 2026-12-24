---
name: motion-studio
description: Make a finished motion-graphics film from one ready-made template (preset) using the Buzzy MCP server. Each preset is a fixed design with its own layout, kinetic type, effects, music, and frame size. You add your photos or a short brief, and the workflow generates the shots the template needs and renders the film. Presets include product launch films, fashion lookbooks and outfit reveals, kinetic typography and lyric videos, sports promos, glitch and city openers, and brand teasers. Use when the user asks for a motion graphics video, a template video, a product launch film, a fashion lookbook video, a kinetic type video, a lyric video, a promo opener, or runs /motion-studio or /motion-studio/<preset>. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: motion-studio
---

# Motion Studio with Buzzy MCP

Pick one preset and get a finished film. A preset is a designed template with a set length, frame size, music, type, and effects. You supply the subject (usually one or more photos, sometimes only a brief), and the workflow makes the stills and clips the template needs, fills its slots, and renders the final video.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models, presets, and steps change.

## When to use

- "Make a product launch film for my earbuds with this photo of me"
- "Turn my outfit photos into a fashion lookbook video"
- "Make a kinetic typography video for these lyrics"
- "I need a 15-second glitch city opener for my channel"
- "/motion-studio" or "/motion-studio/<preset-id>"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Copy the edit of a specific reference video | `katana` or `reference-remix` |
| Creator-style product ad shot like a phone video | `ugc-ads` |
| Polished studio brand commercial (TVC) | `tvc-ads` |
| Single cinematic shot, no template | `cinematic` |
| Single 3D or CGI shot | `3d-cgi` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Most presets need image or video generation, which costs credits and needs approval before each job runs.
3. The user has the rights to the photos and footage they supply.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "motion-studio"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. If the user did not name a preset, let the workflow offer the current presets, with the closest match to the user's request first. Do not guess preset names.
3. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
4. Let the workflow drive the order of tool calls, including media uploads, model choice, `create_project`, generation, and rendering. Rendering runs in Buzzy's project sandbox, using the sandbox tools the workflow names.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same film.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Preset | The chosen preset. If none was named, a short list to pick from. |
| Material | The photos, clips, or audio the preset needs. The workflow asks only for what is still missing (for example, "one more person image"). |
| Plan | The preset, the user's instruction, the input media, how many stills and clips will be generated, the models, and the frame size. The user confirms before anything is generated. |
| Stills | Opening frames for each shot, matched to the template's layout. |
| Clips | One generated clip per shot that needs motion, made from its approved still. |
| Final film | The rendered film with the template's type, effects, and music, as a download link. |

The preset's own music is the film's soundtrack. The user can ask for a replacement track after the film is made.

## Good inputs

Encourage the user to give:

- The preset name, or a sentence about the film they want so the workflow can suggest one
- Clear photos of the subject. Most presets need a person photo, a product photo, or both.
- The words that should appear on screen, such as a brand name, product name, tagline, or lyrics
- Optional: clips they already have, a logo, or brand colors

## Example prompts

```text
/motion-studio
Make a fashion lookbook film from these three outfit photos of me.
```

```text
Make a product launch film for our wireless earbuds.
Here's a photo of the earbuds and case, and a photo of our model.
Brand name: Lumen.
```

```text
Make a kinetic typography video for these lyrics. Red, black, and white.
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
- **`motion-studio` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Unknown preset:** let the workflow list the current presets and pick from that list.
- **Missing photo:** the workflow names the kind of media still needed. Upload that and continue.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
