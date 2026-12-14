# Buzzy MCP — Create product ads, images, and videos with AI

Bring Buzzy's creative tools into ChatGPT and MCP-compatible assistants. Start with a creative brief, product link, or reference asset, then develop images, videos, product ads, and visual stories through conversation.

[Install the ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612) · [Buzzy website](https://www.buzzy.now) · [中文说明](README.zh-CN.md)

## What this repository contains

This repository documents Buzzy's hosted MCP service. It is not the source code of the hosted server, and cloning it does not start a local Buzzy server.

- Hosted endpoint: `https://mcp.buzzy.now/mcp`
- Transport: Streamable HTTP
- Authentication: Buzzy OAuth
- Account required: a Buzzy account with access to the requested generation features

Generation availability, supported inputs, credit costs, and plan limits vary. Check the live tools before starting a task; this repository does not promise free or unlimited generation.

## What you can create

| Workflow | Starting point | Result |
| --- | --- | --- |
| Product ads | Product page, product image, or description | UGC-style showcases, unboxings, and creator-style reviews |
| Brand commercials | Product or brand brief | A guided workflow with storyboards, reference assets, clips, and music |
| Images and short videos | Text or supported reference assets | Model-based visual generation |
| Cinematic and 3D clips | Scene description and optional reference | Short live-action-style or rendered clips |
| Stories and animation | Story idea or script | Guided multi-step creative production |

## Get started in ChatGPT

1. Open the [Buzzy plugin listing](https://chatgpt.com/plugins/plugin_asdk_app_6ad8acf81ccc819193bc600c3a69f612).
2. Install the plugin and connect your Buzzy account when prompted.
3. Mention Buzzy in a conversation and describe your task.
4. Review the proposed generation parameters and cost information before approving generation.
5. Review the result and request refinements.

Availability depends on your ChatGPT plan, region, and workspace settings.

## Connect another MCP client

For a client that supports remote Streamable HTTP and the server's OAuth flow, add:

```text
Name: Buzzy
URL: https://mcp.buzzy.now/mcp
Transport: Streamable HTTP
Authentication: OAuth
```

Client configuration formats differ. Enter the URL in the client's remote-MCP setup and complete sign-in if supported. The ChatGPT installation above is the verified published distribution route; compatibility with other clients should be tested individually. This repository does not claim official directory listings for other clients.

Do not place account tokens, cookies, client secrets, or personal credentials in a public configuration file.

## Example requests

- “Turn this product page into a UGC-style ad. Start by confirming the product details and creative direction.”
- “Develop a brand commercial for this product. Show me the storyboard before generating clips.”
- “Create a promotional image from this product photo. Help me choose a style and aspect ratio.”
- “Make a cinematic clip from this scene. Show the available model settings first.”
- “Turn this story idea into an animated short, reviewing each stage with me.”

These are creative briefs, not guarantees of a particular duration or format. Supported settings depend on the selected model and workflow.

## Tool discovery and generation flow

The connected server's tool definitions are authoritative. Useful entry points include:

| Tool | Purpose |
| --- | --- |
| `list_model` | Discover models and their supported inputs and output settings |
| `load_workflow` | Discover guided creative workflows and load their instructions |
| `quote_credits` | Read the credit estimate for a generation |
| `preview_generation` | Present generation parameters for user confirmation |
| `generate_image`, `generate_video`, `generate_audio` | Submit an approved generation |
| `get_task` | Check the existing asynchronous task and retrieve its result |

For guided workflows, follow their project and asset setup instructions. For direct generation, choose supported settings, obtain the required confirmation, submit once, and poll the returned task. Do not resubmit a task just because it is still running.

## Troubleshooting

- **Sign-in failed:** complete Buzzy OAuth in the MCP client. Do not substitute a made-up token or a ChatGPT-specific client identity in another client.
- **Unsupported setting:** refresh `list_model` and use the selected model's current supported parameters.
- **Insufficient credits:** review your Buzzy account and plan before retrying.
- **Task still running:** continue checking the existing task with `get_task`.
- **Client cannot connect:** verify that it supports the endpoint's transport and authentication requirements. A server connection failure alone does not establish that your account authorization has expired.

For account help, use the support options on the [Buzzy website](https://www.buzzy.now). Never include credentials in a public GitHub issue.

## Privacy and terms

Generation requests can send prompts and reference assets to Buzzy and its processing providers as described in the applicable policies. Review the information you share and the permissions shown during connection.

- [Privacy policy](https://www.buzzy.now/privacy-policy)
- [Terms and conditions](https://www.buzzy.now/terms-and-conditions)

## License

The original documentation in this repository is provided under the [MIT License](LICENSE.md). This license does not grant rights to Buzzy's hosted server implementation, trademarks, third-party models, or generated assets; those remain governed by their applicable terms.
