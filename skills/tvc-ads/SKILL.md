---
name: tvc-ads
description: Make a polished TVC-style brand commercial from a product link, product photo, or short description using the Buzzy MCP server. Studio lighting, cinematic product shots, and a short brand story, for launches, paid social, and brand campaigns. Use when the user asks for a TVC ad, brand commercial, branding ad, product launch film, studio-quality product video, cinematic brand film, or premium product spot. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: tvc-ads
---

# TVC Brand Ads with Buzzy MCP

Turn a product into a short, polished brand commercial: studio-quality product shots, controlled camera moves, and a brand story told over several clips. The look is closer to a TV spot than to a phone video.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a TVC for this product: <Amazon / Shopify / product page URL>"
- "I need a 30-second brand commercial for our new perfume"
- "Turn this product shot into a premium launch video"
- "Make a cinematic brand ad for my headphones, no voiceover"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Creator-style ad where a person talks about or uses the product | `ugc-ads` |
| Package-opening or delivery-to-reveal video | `ugc-unboxing` |
| Single cinematic shot, no product pipeline | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "tvc-ads"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, product parsing, model choice, generation, and `merge_videos`.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same commercial.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Creative direction | Up to 3 short questions: content direction (3 concepts written for this product), who appears (a person, hands only, or product only), and voiceover (none, a few lines, or full narration). Skipped if the user asks to start right away. |
| Product | Product title, description, and images, scraped from the link or written from the photo and text. The user confirms or edits. |
| Selling points | A short selling-point analysis the commercial is built on. The user confirms or edits. |
| Video model and specs | Video model, then duration (under 15s, 15–30s, or 30s–1min), aspect ratio, and resolution. |
| Reference video | Optional. The user can supply a reference ad that the storyboard draws from. |
| Storyboard | Shot-by-shot storyboard cards with visuals, camera, sound, and any spoken lines. The user reviews before any video is made. |
| Character images | When a person appears, a reference image of that person so they look the same in every shot. |
| First frames | Optional opening frame for each segment. |
| Clips and final video | One clip per segment (up to 15s each), then a merged final film, with or without background music. |

Users can skip steps, bring their own assets (a storyboard, a character photo, a reference video), jump ahead, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- A product page URL, or one clear product photo plus the product name
- The length and platform (for example, "30 seconds, 16:9, for YouTube pre-roll")
- The mood and the one message the spot must land
- Optional: who should appear, whether there is a voiceover, and a reference ad they like

## Example prompts

```text
Make a TVC for this product: https://www.example.com/products/EXAMPLE
30 seconds, 16:9, no voiceover, calm luxury mood.
```

```text
Here's a photo of our new smartwatch. Make a brand commercial with
hands-only shots, dark studio lighting, and one spoken line at the end.
```

```text
Make a 15-second launch spot for this serum for women 25-40.
Product-only shots, soft morning light. Skip the questions and start.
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
- **`tvc-ads` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
