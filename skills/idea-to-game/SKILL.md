---
name: idea-to-game
description: Turn a game idea, a reference image, or a gameplay video into an original, playable browser game built with Three.js and WebGL, using the Buzzy MCP server. The workflow makes or studies a gameplay concept video, generates the game's images, 3D models, sound effects, and music, builds the game, plays it, and compares it with the video. Use when the user asks to "turn this idea into a game", "make this video playable", "make a game from this AI gameplay clip", "build a browser game", "make a Three.js or WebGL game", or "make a 3D web game from this concept art". Builds original games only, not copies of existing commercial games, and not Unity, Unreal, or Godot projects. Requires the Buzzy MCP server at https://mcp.buzzy.now/mcp.
license: MIT
metadata:
  author: Buzzy AI, Inc.
  homepage: https://www.buzzy.now
  mcp-server: https://mcp.buzzy.now/mcp
  buzzy-workflow: idea-to-game
---

# Idea to Game with Buzzy MCP

Turn an idea into a game someone can play in the browser. Start from a sentence, a reference image, or a gameplay video. The workflow treats the video as the game design: its camera, look, and one core mechanic. It generates the art, 3D models, and sound with Buzzy, builds a Three.js game with a real start, goal, and end, then plays the game itself and checks it side by side against the video.

This skill is a thin entry point. The full production instructions live on the Buzzy MCP server and are loaded at run time, so they stay current as models and steps change.

## When to use

- "Make a game where a fox follows tracks through a storybook forest"
- "Here's an AI gameplay clip. Make it playable in the browser."
- "Turn this concept art of a rooftop robot into a game"
- "Rebuild this video as a Three.js game"

Do not use this workflow to copy an existing commercial game, its characters, logos, names, or levels. The workflow builds original worlds only. It does not make Unity, Unreal, or Godot projects.

Use a different Buzzy workflow for these requests:

| Request | Workflow |
| --- | --- |
| Single 3D or CGI video clip, not a game | `3d-cgi` |
| Long animated story or micro-film | `ai-animation` |
| Single cinematic shot | `cinematic` |

## Requirements

1. The Buzzy MCP server is connected: `https://mcp.buzzy.now/mcp` (Streamable HTTP, Buzzy OAuth). See [Connect](#connect) below.
2. The user has a Buzzy account with credits. A game needs many generations (a concept video if none is supplied, plus images, 3D models, and audio). Each one costs credits and needs approval before it runs.
3. The workflow writes and runs code: the game itself (HTML and JavaScript) and helper scripts that study the video, record playtests, and compare frames. This code runs in Buzzy's project sandbox through the sandbox tools the workflow names. The user should review the delivered code before running it on their own machine or publishing it.

If the `load_workflow` tool is not available, the server is not connected. Show the user the connect step and stop.

## How to run it

1. Call `load_workflow` with `workflow: "idea-to-game"`. Follow the returned instructions exactly. They are the source of truth and override anything in this file.
2. When the loaded workflow lists bundled reference files, load each one with `load_workflow_bundle_file` using the exact path it gives. Read only the files needed for the current step.
3. Let the workflow drive the order of tool calls, including `create_project`, media uploads, the concept video, asset generation, building, and playtesting.

### Rules to keep even before the workflow loads

- **Ask before you spend.** Every image, video, audio, or 3D generation is previewed with `preview_generation` and needs the user's explicit confirmation. Never treat an earlier "ok" as approval for a new generation.
- **Poll, don't resubmit.** `generate_image`, `generate_video`, and `generate_audio` return a `task_id`. Call `get_task` with that ID until it reaches a terminal state. Submitting again creates a second paid job.
- **Use live model settings.** Pick aspect ratio, resolution, and duration only from values returned by `list_model` for the chosen model. Do not hard-code them.
- **One project per run.** Reuse the `project_id` from `create_project` for every later call in the same game.
- **Out of credits:** when `get_task` fails because of credits or plan limits, call `show_upgrade_plan` with the project ID. Do not retry the generation.
- **Original work only.** Do not use characters, logos, names, or level designs from existing games or films.

## What the user gets

| Step | What the user sees and approves |
| --- | --- |
| Game idea | For a text or image start, up to three short questions about what the player does, the world, and the pace. Skipped if the request is already clear. |
| Concept video | A short gameplay concept video showing one original mechanic. Skipped if the user supplies a gameplay video. |
| Game spec | Camera, hero, core mechanic, world layout, palette, light, and the key moment the video shows, written before any code. |
| Assets | Generated images, textures, 3D models, sound effects, and music, made one at a time and checked before use. |
| First playable | A browser game with keyboard and gamepad controls, a goal, progression, an end, and restart. |
| Playtest and fixes | The agent plays the game, records a take, compares it with the video at fixed spots, and builds an improved version. |
| Delivery | The game files with a README (concept, controls, assets used, measured play time), side-by-side frames, a recorded best take, and an honest list of what differs from the video. |

## Good inputs

Encourage the user to give:

- What the player does, in one sentence (for example, "flip gravity to cross a floating city")
- Optional: a reference image for the character, world, or art style
- Optional: a gameplay video, real or AI-generated, to use as the design
- The feel they want, such as relaxed exploration, a timed run, or rising difficulty

## Example prompts

```text
Make a browser game: a small orange fox races against a timer
through a storybook forest, jumping between mossy platforms.
```

```text
Here's an AI gameplay clip of a girl turning the world upside down.
Make it playable in the browser with Three.js.
```

```text
Turn this concept art of a rooftop robot into a game where you
glide between towers. Keyboard controls are fine.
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
- **`idea-to-game` not found:** call `load_workflow` with no arguments to list the current workflows and pick the closest match.
- **Setting rejected:** call `list_model` again and use only the values listed for that model.
- **Task still running:** keep calling `get_task` with the same task ID.
- **Request is a known commercial game:** explain that the workflow builds original games, and offer an original take on the same kind of mechanic.
