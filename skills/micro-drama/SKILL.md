---
name: micro-drama
description: Make a vertical micro-drama series (short drama, 短剧, mini-series, episodic short video) from a one-line premise, a written story, or an uploaded story file using the Buzzy MCP server. Buzzy writes the series outline, draws the cast and sets, storyboards each episode, generates the shots one by one, and merges each episode and the full series. Use when the user asks for a micro drama, short drama series, vertical drama, TikTok or Reels drama episodes, a cliffhanger mini-series, or wants to turn a story or novel chapter into episode clips. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: micro-drama
---

# Micro Drama with Buzzy MCP

Turn a story into a vertical short-drama series: a few short episodes, each built from shot-by-shot clips that end on a hook for the next one. The input can be a single idea ("a maid discovers she is the heiress"), a full story, or an uploaded story file.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a 3-episode micro drama about a maid who finds out she's the real heiress"
- "Turn this story into a vertical short drama series" (with pasted text or an uploaded file)
- "I want a TikTok drama series, 5 episodes, about 1 minute each"
- "Make episode clips from chapter 1 of my novel"

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| One longer live-action film, not split into episodes | `ai-story` |
| Long-form animated story | `ai-animation` |
| Faceless explainer or presenter reel on a topic | `faceless-reels` |
| Product ad with a creator on camera | `ugc-ads` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. Generations cost credits and need approval before they run.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "micro-drama"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives.
3. Let the workflow drive the order of tool calls, including `create_project`, style choice, model choice, image and video generation, and `merge_videos`.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image or video generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image` and `generate_video` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick resolution and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same series.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Story direction | If the idea is vague, a choice of 3 plot directions. Skipped when the user already gave a clear story. |
| Visual style | A style picked from Buzzy's micro-drama style library, or skipped for a default soft photoreal look. |
| Episodes and length | Number of episodes and the target length of each episode. Video is always vertical 9:16. |
| Story workbench | The series premise, characters, and hooks, printed in chat. The user continues or asks for changes. |
| Episode outline | An episode-by-episode outline plus the episode 1 script and the list of characters, props, and sets it needs. |
| Cast and sets | One image per new character, prop, and location. The user can regenerate any of them. |
| Video model and resolution | Chosen after the cast images are ready. |
| Episode board | Shot-by-shot descriptions for the episode, with timing and dialogue. The user reviews before any clip is made. |
| Shots | One clip at a time. The user keeps or redoes each clip. Each new clip starts from the last frame of the kept one, so the episode flows. |
| Episode and series merge | Each finished episode is merged into one video. When every episode is done, the user can merge them into one full series video. |

Dialogue and on-screen story text follow the language of the user's story. Users can skip steps, bring their own assets, jump ahead, or revise an earlier step. The workflow handles these without restarting.

## Good inputs

Encourage the user to give:

- A premise, a full story, or a story file (one file, or say which file is the story)
- How many episodes and roughly how long each one should be
- The genre and tone (revenge, romance, family secret, thriller)
- Optional: how characters look, where it takes place, and how each episode should end

## Example prompts

```text
Make a micro drama: a poor delivery rider is secretly the heir to a
hotel empire, and his ex-girlfriend's new boss is his own father.
3 episodes, about 30 seconds each.
```

```text
Here's my story (pasted below). Turn it into a 5-episode vertical
short drama. Keep my plot and ending exactly as written.
```

```text
Short drama, romance, enemies to lovers in a law firm.
2 episodes of 1 minute. End episode 1 on a cliffhanger.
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
- **`micro-drama` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
