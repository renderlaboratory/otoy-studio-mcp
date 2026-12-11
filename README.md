# OTOY Studio MCP server

Create images, video, 3D models, audio and Gaussian splats from ChatGPT, Claude or your coding agent with [OTOY Studio](https://otoy.studio), the production studio from the makers of OctaneRender.

```
https://canvas-mcp.otoy.studio/mcp
```

- **No API keys.** Sign in once with your OTOY Studio account (OAuth).
- **100+ models in one server.** Seedance 2.5, Kling 4.0, MiniMax H3, Nano Banana Pro, GPT Image, Hyper3D Rodin, Meshy, ElevenLabs, Topaz and more, including native 4K video. See every model and price at [otoy.studio/models](https://otoy.studio/models).
- **Prices before you run.** Your agent can check a model's price and your balance first. Runs use the same credits as the app, and failed or cancelled runs are refunded.
- **Free to try.** The free plan includes 100 credits a month, every model, commercial use allowed.
- Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `studio.otoy/studio`.

Full setup page: [otoy.studio/mcp](https://otoy.studio/mcp)

## Quick start: let your agent do it

Paste this into your agent:

```
Read https://otoy.studio/mcp.md and connect the OTOY Studio MCP server, then tell me when I need to sign in.
```

## Setup by client

### Claude Code

```bash
claude mcp add otoy-studio --scope user --transport http https://canvas-mcp.otoy.studio/mcp
```

Restart Claude Code if it is running, run `/mcp`, select `otoy-studio`, choose Authenticate, and sign in with your OTOY Studio account.

### Claude app (web and desktop)

Open **Settings**, then **Connectors**, choose **Add custom connector**, name it OTOY Studio, paste `https://canvas-mcp.otoy.studio/mcp`, choose **Connect** and sign in.

### ChatGPT (web)

1. Open **Plugins** in the sidebar, then **Add**, then **Add custom MCP server**.
2. Name it OTOY Studio, paste `https://canvas-mcp.otoy.studio/mcp` as the server URL and keep Authentication on OAuth.
3. Tick the acknowledgement, choose **Create as a plugin**, then **Continue to OTOY Studio** and sign in.
4. In a chat, type `@OTOY Studio` and ask, for example, "check my credit balance" or "create a product photo of a ceramic mug on a wooden table, tell me the price first".

### Codex

```bash
codex mcp add otoy-studio --url https://canvas-mcp.otoy.studio/mcp
```

Codex opens the sign-in in your browser. To sign in again later: `codex mcp login otoy-studio`.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` for one project). A ready file is in [`config/cursor-mcp.json`](config/cursor-mcp.json).

```json
{
  "mcpServers": {
    "otoy-studio": { "url": "https://canvas-mcp.otoy.studio/mcp" }
  }
}
```

Sign in with your OTOY Studio account when Cursor prompts you.

### VS Code

Open the Command Palette, run **MCP: Add Server**, choose **HTTP**, paste `https://canvas-mcp.otoy.studio/mcp` and sign in when prompted.

### Gemini CLI

```bash
gemini mcp add --scope user --transport http otoy-studio https://canvas-mcp.otoy.studio/mcp
```

Start Gemini CLI, run `/mcp auth otoy-studio` and sign in.

## Tools

| Group | Tools |
|---|---|
| Find a model and check the price | `list_endpoints`, `get_endpoint_docs`, `get_endpoint_schema`, `get_pricing`, `get_balance` |
| Run jobs in the background | `run_endpoint`, `check_job`, `list_jobs`, `cancel_job`, `forget_job`, `render_job_media` |
| Bring in your own files | `upload_file`, `request_upload_url`, `confirm_upload`, `list_files`, `get_file_url` |
| Look back at past runs | `list_generations`, `share_media` |

Long video and 3D renders keep running while your agent works on something else.

## Example prompts

More in [`examples/prompts.md`](examples/prompts.md).

- **Hero video:** "Look at this landing page and create a short, looping hero video that fits it. Tell me the price before you run anything, then save the clip to the project and wire it in."
- **Placeholder art:** "Find the placeholder images in this project and replace them with new ones that match the style of the site. Check my credit balance first and show me the total cost."
- **Game assets:** "Create a low-poly treasure chest as a 3D model, compare the price of two 3D models first, and save the file to assets/models."
- **Voiceover:** "Write a 20-second voiceover script from this README, create it with ElevenLabs, and save the audio to the project."

## FAQ

**Do I need an API key?** No. You sign in with your OTOY Studio account through OAuth.

**Can I run it on a remote machine or in CI?** Sign-in opens a browser and returns to your local machine, so connect the server somewhere you can open one.

**Are outputs private?** Outputs are saved to your OTOY Studio files. Sharing is opt-in, and a share link is permanent, so ask your agent to share only what you want public.

## Learn more

- [Setup page](https://otoy.studio/mcp)
- [All models and prices](https://otoy.studio/models)
- [Task guides](https://otoy.studio/guides)
- [Workflow recipes](https://github.com/renderlaboratory/otoy-studio-workflows)
- [Pricing](https://otoy.studio/pricing)

Questions or bugs: [open an issue](https://github.com/renderlaboratory/otoy-studio-mcp/issues).
