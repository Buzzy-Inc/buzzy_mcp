---
name: ugc-ads
description: Make a UGC-style product video ad (TikTok, Instagram Reels, YouTube Shorts) from a product link, product photo, or short description using the Buzzy MCP server. Use when the user asks for a UGC ad, creator-style product video, TikTok or Reels ad, shoppable short, product review video, or drops an Amazon or Shopify product URL and asks for a video. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: ugc-ads
---

# UGC Ads with Buzzy MCP

Turn a product into a short, creator-style video ad: a real-looking person holds, unboxes, tries, or talks about the product, shot like a phone video for TikTok, Instagram Reels, or YouTube Shorts.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a UGC ad for this product: <Amazon / Shopify / product page URL>"
- "Turn this product photo into a TikTok ad"
- "I need a 15-second creator review video for my skincare serum"
- "Make a Reels ad where someone unboxes and tries this"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Polished studio brand commercial (TVC) | `tvc-ads` |
| Package-opening or delivery-to-reveal video | `ugc-unboxing` |
| Single cinematic shot, no product pipeline | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "ugc-ads"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, product parsing, model choice, and generation.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same ad.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Content direction | 3 concrete ad concepts for this product (for example, kitchen unboxing, mini story, mirror-selfie review). Skipped if the user asks to start right away. |
| Product | Product title, description, and images, scraped from the link or written from the photo and text. The user confirms or edits. |
| Selling points | A short selling-point analysis the ad is built on. The user confirms or edits. |
| Video model and specs | Video model, then language, aspect ratio (9:16 by default), duration (under 15s, 15–30s, or 30s–1min), and resolution. |
| Creator and scene | Optional reference images for the on-camera person and the setting. |
| Storyboard | Shot-by-shot script with timing, action, and voiceover. The user reviews before any video is made. |
| First frames | Optional opening frame for each segment. |
| Clips and final video | One clip per segment (up to 15s each), then a merged final video, with or without background music. |

Users can skip steps, bring their own assets (a creator photo, a script, a first frame), jump ahead, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- A product page URL, or one clear product photo plus a sentence about what it is
- The platform and length (for example, "TikTok, under 15 seconds")
- The audience and the one thing the ad must get across
- Optional: who should be on camera, the setting, and the spoken language

## Example prompts

```text
Make a UGC ad for this product: https://www.amazon.com/dp/EXAMPLE
TikTok, 9:16, under 15 seconds, English voiceover.
```

```text
Here's a photo of our sparkling water. Make a Reels ad where a woman
grabs it from the fridge after a workout and says it tastes clean.
```

```text
Make a 30-second creator review of this serum for women 25-40.
Focus on texture and the "no sticky feel" claim. Skip the questions and start.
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
- **`ugc-ads` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
