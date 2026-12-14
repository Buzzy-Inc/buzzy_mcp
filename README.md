# Buzzy MCP — Agentic Canvas for Video Generation

**Create Long AI Films, Marketing Ads, Social Media Videos, and Short Drama with reusable AI workflows.**

Buzzy is an agentic canvas for video creation: a workspace for developing an idea into a complete video production, connecting scripts, characters, scenes, reference assets, generated clips, and assembly through reusable AI workflows.

The focus is the whole creative process. Image, video, and audio generation are building blocks within a connected production workflow. Plan the story, develop its visual world, produce scenes, and review the results through conversation.

[Install in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612) · [Explore Buzzy](https://www.buzzy.now)

## Four core creative directions

| Direction | What you can develop |
| --- | --- |
| **Long AI Films** | Live-action-style or animated films across multiple scenes, from story and script to character references, storyboards, clips, and assembly |
| **Marketing Ads** | UGC-style ads and brand commercials developed from a product link, reference asset, or campaign brief |
| **Social Media Video** | Narrative, promotional, and creator-style videos shaped around an audience, message, and publishing format |
| **Short Drama** | Character-driven stories with scene-by-scene development, visual references, and structured production workflows |

## An agentic canvas for the whole production

### Build beyond a single clip

Long-form video needs a connected process: a developing story, character references, scenes with clear intent, and clips that belong together. Buzzy organizes these stages into guided creative workflows so you can develop the production step by step.

Long videos are assembled from scenes and clips. Individual generation duration depends on the selected model; long-form production does not mean a single generation request produces a complete long film.

### Reuse workflows, adapt the creative

A useful creative process should be repeatable. Buzzy emphasizes reusable AI workflows that carry a task through planning, reference creation, production, and review. Apply a workflow structure to another brief, product, or story, then adapt the creative decisions at each stage.

Reusing the production approach does not make new generations free. Available workflow and asset operations depend on the connected service; new generations can require credits, time, and approval.

### Review each creative stage

Review a story before producing its scenes. Refine a storyboard before generating clips. Revisit the creative direction as the project develops. The agentic canvas connects these decisions with project assets and the next production step.

## Example creative briefs

- **Long AI Film:** “Develop a five-minute science-fiction film from this idea. Start with the story and character references, then propose a scene-by-scene production plan for me to review.”
- **Marketing Ads:** “Develop a brand commercial from this product page. Start with the audience, selling points, and storyboard before generating footage.”
- **Social Media Video:** “Turn this concept into a social media video. Help me choose the format, structure the story, and review the production stages.”
- **Short Drama:** “Develop a short drama around these two characters. Start with the story arc, dialogue, and scene plan, then guide me through production.”
- **Reusable workflows:** “Use the same production workflow for a new product brief. Identify which creative decisions and reference assets need to change.”

These are starting briefs. Confirm the available workflow, output settings, production scope, and costs before generating. They do not guarantee a particular duration or automatic asset transfer between projects.

## Get started in ChatGPT

1. Open the [Buzzy plugin listing](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612).
2. Install the plugin and connect your Buzzy account.
3. Describe the film, ad, social video, or drama you want to create. Include your script, product link, or reference material.
4. Review the proposed creative workflow and production plan.
5. Approve the required generation settings, review each stage, and request refinements.

Availability depends on your ChatGPT plan, region, workspace settings, and Buzzy account. Generation costs and limits depend on the selected workflow, models, and plan.

## Connect through MCP

This repository introduces Buzzy's hosted MCP service. It does not contain the hosted server's source code; cloning it does not start a local server.

```text
Name: Buzzy
Endpoint: https://mcp.buzzy.now/mcp
Transport: Streamable HTTP
Authentication: Buzzy OAuth
```

For another MCP client, add this endpoint through its remote-server setup and complete OAuth if supported. Client formats and authentication support vary; test compatibility individually. The ChatGPT plugin above is the published distribution route documented here.

Do not commit credentials, tokens, cookies, or client secrets to a public repository.

## Discover workflows and production tools

Use the connected server's current tool definitions as the source of truth.

| Tool | Role in production |
| --- | --- |
| `load_workflow` | Discover creative workflows and load their production instructions |
| `create_project` | Set up a project for a guided multi-step workflow |
| `list_model` | Discover models and their supported inputs and output settings |
| `quote_credits` | Read the estimated credit cost of a generation |
| `preview_generation` | Review generation parameters and obtain required confirmation |
| `generate_image`, `generate_video`, `generate_audio` | Produce approved visual and audio building blocks |
| `get_task` | Track an existing asynchronous generation and retrieve its result |

Follow the loaded workflow's project, reference, asset, and assembly instructions. Not every Buzzy website feature is necessarily exposed as a standalone MCP tool. Poll running tasks using their existing task IDs rather than submitting them again.

## Troubleshooting

- **Connection or sign-in issues:** complete Buzzy OAuth and verify the client's remote MCP support.
- **Unavailable workflow:** refresh workflow discovery and follow the returned instructions.
- **Unsupported setting:** refresh `list_model` and select parameters supported by the chosen model.
- **Insufficient credits:** review your Buzzy plan and balance before retrying.
- **Task still running:** continue checking the existing task with `get_task`.

For account help, use support options on the [Buzzy website](https://www.buzzy.now). Never post credentials in public GitHub issues.

## Privacy, terms, and license

Prompts, scripts, and reference assets may be sent to Buzzy and its processing providers as described in the applicable policies. Review the information you share and the permissions shown during connection.

- [Privacy policy](https://www.buzzy.now/privacy-policy)
- [Terms and conditions](https://www.buzzy.now/terms-and-conditions)
- [Repository documentation license](LICENSE.md)

The MIT license applies to original documentation in this repository. It does not license Buzzy's hosted implementation, proprietary canvas and workflow systems, trademarks, third-party models, or generated assets.
