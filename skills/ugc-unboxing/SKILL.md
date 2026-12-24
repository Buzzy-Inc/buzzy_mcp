---
name: ugc-unboxing
description: Make a UGC-style unboxing video (TikTok, Instagram Reels, YouTube Shorts) from a product link, product photo, or short description using the Buzzy MCP server. A real-looking person receives a parcel, opens it, reveals the product, and gives a first reaction, shot like a phone video. Use when the user asks for an unboxing video, package-opening reel, delivery-to-reveal video, "unbox this product", parcel opening video, or first-impressions unboxing for paid social. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: ugc-unboxing
---

# UGC Unboxing with Buzzy MCP

Turn a product into a short, creator-style unboxing video: the parcel arrives, the box opens, the product comes out, and the person on camera reacts. It is shot like a casual phone video for TikTok, Instagram Reels, or YouTube Shorts, with the real sounds of tape and cardboard kept in.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make an unboxing video for this product: <Amazon / Shopify / product page URL>"
- "Turn this product photo into a TikTok unboxing"
- "I need a 20-second delivery-to-reveal video for my coffee machine"
- "Here's our shipping box and the product. Make someone unbox it on camera"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Creator-style ad where a person talks about or uses the product | `ugc-ads` |
| Polished studio brand commercial (TVC) | `tvc-ads` |
| Single cinematic shot, no product pipeline | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "ugc-unboxing"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, model choice, product parsing, generation, and `merge_videos`.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same video.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Video model and specs | Video model, then spoken language, aspect ratio (9:16 when the model offers it), resolution, and duration (under 15s, 15–30s, or 30s–1min). |
| Unboxing angle | 3 concrete unboxing angles for this product (for example, on-camera reaction, delivery story, on-camera with close-up inserts). Skipped if the user asks to start right away. |
| Outer packaging | Whether the user has a photo of the real shipping box or retail packaging. If not, the video continues without a packaging image. Buzzy does not invent a branded box. |
| Product | Product title, description, and images, scraped from the link or written from the photo and text. The user confirms or edits. |
| Presenter and room | Reference images of the person on camera and the room they unbox in, so both stay the same in every shot. Generated only after the user agrees, or skipped. |
| Storyboard | Shot-by-shot script covering parcel, opening, reveal, and first reaction, with timing, action, and spoken lines. The user reviews before any video is made. |
| First frames | Optional opening frame for each segment. |
| Clips and final video | One clip per segment (up to 15s each), then a merged final video, with or without background music. |

The video has no burned-in captions or on-screen text. Spoken lines and the original sound stay in.

Users can skip steps, bring their own assets (a packaging photo, a presenter photo, a script), jump ahead, change the video model, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- A product page URL, or one clear product photo plus a sentence about what it is
- A photo of the outer packaging, if they want the real box on camera
- The platform, length, and spoken language (for example, "TikTok, 20 seconds, English")
- Optional: who should be on camera and where they open the parcel

## Example prompts

```text
Make an unboxing video for this product: https://www.amazon.com/dp/EXAMPLE
TikTok, 9:16, 15-30 seconds, English.
```

```text
Here are two photos: our shipping box and the speaker inside.
Make a video where a guy brings the parcel in from the door,
opens it on the couch, and is surprised by how small it is.
```

```text
Make a 20-second unboxing of this skincare set for women 25-40.
No packaging photo. Skip the questions and start.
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
- **`ugc-unboxing` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
