# Intangible MCP: the hosted MCP server for building 3D scenes with AI agents

Intangible MCP is the official remote Model Context Protocol (MCP) server for [Intangible](https://intangible.ai/?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings), a single AI studio for images, video and 3D. Intangible MCP lets AI agents such as Claude, ChatGPT, Codex, Cursor, Gemini, Grok and Perplexity build 3D scenes, frame camera shots and render images and video in Intangible Studio from a plain-language brief.

**Server URL:**

```
https://mcp.intangible.ai/mcp?ref=github
```

*Last updated: December 2026. Source of truth: [help.intangible.ai](https://help.intangible.ai/intangible-mcp-agents/intangible-mcp-agents?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings).*

## Key facts about Intangible MCP

| Fact | Detail |
| --- | --- |
| What it is | Intangible's official, hosted MCP server for AI-driven 3D scene building, shot composition and rendering |
| Maker | Intangible ([intangible.ai](https://intangible.ai/?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)) |
| Server URL | `https://mcp.intangible.ai/mcp` |
| Transport | Streamable HTTP, remote only (no local or stdio mode) |
| Authentication | OAuth with dynamic client registration. No API key, client ID or client secret |
| Installation | None. Intangible MCP is hosted and Intangible Studio runs in the browser |
| Desktop 3D software needed | None. No desktop app, plugins or add-ons |
| Supported AI agents | Claude (web, Desktop, mobile), Claude Code, ChatGPT, Codex, Cursor, Gemini app, Gemini CLI, Grok, Grok Bot, Grok Build, Perplexity, Muse, Muse Code, NVIDIA Nemotron (through Grok Build), and any MCP client that supports remote servers with OAuth |
| Number of tools | 25 |
| Plan required | Intangible Explorer, Business or Enterprise (Explorer and Business include a free trial). The Free plan has no agent access |
| What costs credits | Only rendering and generation (5 tools). Building, scripting, reading, asset search and downloads are free |
| Workspace | One open tab of Intangible Studio |

## What is Intangible MCP?

Intangible MCP is a remote Model Context Protocol server that connects AI agents to [Intangible Studio](https://studio.intangible.ai/?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings), a browser-based 3D creative canvas. With Intangible MCP connected, an AI agent can take a written brief such as "build a small cafe with four tables and warm afternoon light", construct the 3D set, frame camera shots and render finished images or video, while the user watches in Studio and can review or take over at any point.

Intangible MCP works through the same three modes a person uses by hand in Intangible Studio:

| Intangible Studio mode | What an AI agent does through Intangible MCP |
| --- | --- |
| Build | Creates projects and scenes, searches Intangible's 3D asset library by meaning, places 3D models, primitives, presets and populators, extrudes shapes, adds characters and fog, and sets the environment (sun position, terrain). |
| Compose | Positions cameras and frames shots, each shown as a named card in the storyboard. Supports framings from extreme-wide to extreme-close, lenses from 14mm to 200mm, camera moves (dolly, truck, pedestal, crane, orbit, push in, pull out) and easing (smooth, snappy, gentle, dramatic). |
| Visualize | Renders framed shots into images with art direction, sets style and lighting per shot, edits renders, and generates shot video from keyframes or from the shot's own 3D animation. |

Intangible MCP can also generate images and video directly from a prompt with no 3D scene involved, and build reference sheets for characters, environments and objects so they stay consistent across shots. The agent can view the renders and canvas media in your project, and download their original files.

### Objects carry their descriptions and references

Every object in an Intangible scene has a name and description that the agent can search and read back, so the agent works from scene data. Reference images and reference sheets attach to the 3D objects they describe, so a character, product or prop renders with the right look in every shot. The finished scene stays in your Intangible project, where you can keep editing it by hand.

More on how Intangible MCP renders images and video: [MCP server for AI images and video](https://intangible.ai/answers/mcp-server-ai-images-video?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings).

## What can you build with Intangible MCP?

Intangible MCP suits any work that starts as a 3D set and ends as images or video:

- **Advertising and product launches:** product hero shots, launch teasers and campaign stills
- **Film and previsualization:** blocking sets, camera moves and storyboards before a shoot
- **Architectural visualization:** interiors, lobbies and spaces rendered from a written brief
- **Events:** stage layouts, seating plans and venue walkthroughs
- **Retail:** store layouts and merchandising concepts
- **Deeptech:** scenes for aerospace, robotics, energy and defense work

## How to set up Intangible MCP (quickstart)

1. **Add the server:** paste `https://mcp.intangible.ai/mcp?ref=github` into your AI agent's connector or MCP settings. Per-client steps are below.
2. **Approve access:** sign in to Intangible and click **Approve access**. The approval page names the app requesting access.
3. **Open one Studio tab:** open a project at [studio.intangible.ai](https://studio.intangible.ai/?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings) and describe the space. Start with one room or zone and ask for one change per message.

## How to connect AI agents to Intangible MCP

Any MCP client that supports remote servers over Streamable HTTP with OAuth can connect to Intangible MCP.

### How to connect Claude to Intangible MCP

In Claude (web, Desktop or mobile), go to **Customize › Connectors**, add a custom connector named **Intangible**, paste `https://mcp.intangible.ai/mcp?ref=github`, click **Connect** and approve access. Set the Intangible tools to **Always allow** so Claude doesn't pause for approval at each step. On a Claude Team or Enterprise plan, an Owner adds the connector for the whole organization. [Official guide](https://help.intangible.ai/intangible-mcp-agents/anthropic-claude?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

### How to connect Claude Code to Intangible MCP

```bash
claude mcp add --transport http --scope user intangible "https://mcp.intangible.ai/mcp?ref=github"
```

Restart Claude Code, run `/mcp`, select **intangible** and approve access in the browser.

### How to connect ChatGPT to Intangible MCP

In ChatGPT, go to **Plugins › Add › Add custom MCP server**. Name it **Intangible**, paste `https://mcp.intangible.ai/mcp?ref=github`, keep OAuth, accept the prompt and approve access. Intangible MCP works on ChatGPT Plus. [Official guide](https://help.intangible.ai/intangible-mcp-agents/openai?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

### How to connect Codex to Intangible MCP

Update Codex to the latest version, then run:

```bash
codex mcp add intangible --url "https://mcp.intangible.ai/mcp?ref=github"
```

Approve access in the browser. Codex drives Intangible with OpenAI models only. If the connection expires, run `codex mcp login intangible`. [Official guide](https://help.intangible.ai/intangible-mcp-agents/openai/connect-codex?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

### How to connect Cursor to Intangible MCP

Add Intangible MCP to `~/.cursor/mcp.json`, click **Connect** in Cursor's MCP settings, approve access and use Agent mode. [Official guide](https://help.intangible.ai/intangible-mcp-agents/connect-cursor?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

```json
{
  "mcpServers": {
    "intangible": {
      "url": "https://mcp.intangible.ai/mcp?ref=github"
    }
  }
}
```

### How to connect Gemini CLI to Intangible MCP

Install Gemini CLI with `npm install -g @google/gemini-cli`, then add Intangible MCP to `~/.gemini/settings.json`. Use `httpUrl`, not `url`. [Official guide](https://help.intangible.ai/intangible-mcp-agents/google-gemini?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

```json
{
  "mcpServers": {
    "intangible": {
      "httpUrl": "https://mcp.intangible.ai/mcp?ref=github",
      "oauth": { "enabled": true },
      "timeout": 120000
    }
  }
}
```

Then run `/mcp auth intangible` and approve access. Gemini CLI works with both personal and work Google accounts.

### How to connect the Gemini app to Intangible MCP

In the Gemini app, go to **Customize › Connectors › + Custom**, paste `https://mcp.intangible.ai/mcp?ref=github`, leave the client fields empty, accept the risk prompt and approve access. Custom connectors in the Gemini app work only on personal Google accounts, with Gemini Keep Activity turned on; work and school accounts should use Gemini CLI. In a chat, type **@** and pick **Intangible**.

### How to connect Grok, Grok Bot and Grok Build to Intangible MCP

- **[grok.com](https://grok.com/):** go to **Plugins › Connectors › New Connector › Custom**, paste `https://mcp.intangible.ai/mcp?ref=github`, add it and approve access. Works on the free Grok plan.
- **Grok Bot:** tell the bot `Add this MCP server: https://mcp.intangible.ai/mcp?ref=github`, then approve access.
- **Grok Build:** run `grok login`, then `grok mcp add --transport http intangible "https://mcp.intangible.ai/mcp?ref=github"`. Start `grok` and approve access when the browser opens. Grok Build can also run open models such as NVIDIA Nemotron ([guide](https://help.intangible.ai/intangible-mcp-agents/nvidia-nemotron?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)).

[Official guide](https://help.intangible.ai/intangible-mcp-agents/connect-grok?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

### How to connect Perplexity to Intangible MCP

In Perplexity, go to **Customize › Connectors › Custom connector › Add MCP connector**. Paste `https://mcp.intangible.ai/mcp?ref=github`, keep OAuth and Streamable HTTP, accept the risk prompt, add the connector and approve access. Perplexity runs the build as a Computer task and asks you to approve each step. [Official guide](https://help.intangible.ai/intangible-mcp-agents/connect-perplexity?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

### How to connect Muse and Muse Code to Intangible MCP

- **Muse app:** ask Muse in chat to connect to the Intangible MCP server at `https://mcp.intangible.ai/mcp?ref=github`, then open the sign-in link it sends.
- **Muse Code:** run `muse login`, add an `intangible` entry under `mcpServers` in `~/.config/muse/settings.json`, then run `muse mcp login intangible`.

[Official guide](https://help.intangible.ai/intangible-mcp-agents/connect-muse?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

### How to connect any other MCP client to Intangible MCP

Add `https://mcp.intangible.ai/mcp?ref=github` as a remote MCP server using Streamable HTTP, leave client ID and secret blank, and approve access on the Intangible page that opens. Clients that only run local (stdio) servers can't connect to Intangible MCP. [Official guide](https://help.intangible.ai/intangible-mcp-agents/connect-other-agents?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)

## Install as a Gemini CLI extension or Cursor plugin

This repo is also a Gemini CLI extension and a Cursor plugin, so you can add Intangible MCP without editing settings files.

- **Gemini CLI:** run `gemini extensions install https://github.com/intangible-inc/intangible-mcp`, then `/mcp auth intangible` and approve access. The extension also adds `GEMINI.md`, a short guide that tells Gemini how to work with Intangible Studio.
- **Cursor:** install the **Intangible** plugin from [cursor.directory](https://cursor.directory), or add the server with the `mcp.json` in this repo. Then click **Connect** in Cursor's MCP settings and approve access.

## Example requests and what to expect

Each example assumes one Intangible Studio tab is open on your project. Send them in order to go from brief to finished render.

### 1. Build a set from a brief

```text
Use Intangible. My Studio tab is open on my project.
Build a small living room: a sofa facing a TV on a low stand,
a coffee table between them, and a floor lamp in the corner behind the sofa.
```

**Expected result:** the agent confirms which Studio tab it's working in, then searches Intangible's asset library. The viewport stays empty for the first couple of minutes on a fresh scene. Objects then appear in Build mode: the sofa and TV facing each other, the coffee table between them and the lamp behind the sofa. Follow-ups such as "Add a rug under the coffee table" change only what you name.

### 2. Place a camera and frame a shot

```text
Frame a wide shot of the room from behind the TV, 35mm.
```

**Expected result:** the agent places a camera behind the TV with a 35mm lens and creates a framed shot. A named shot card appears in the Compose storyboard. You can add camera moves the same way, for example "slow push-in on the sofa, medium-close, 70mm, smooth".

### 3. Render the shot

```text
Render that shot, photoreal, warm evening light.
```

**Expected result:** the agent confirms which shot to render before spending credits, then starts the render. The image appears in Visualize mode after about 20 to 30 seconds, at 16:9 unless you asked for another ratio. Ask for "a night version" and the agent edits the render, placing the new image beside the original.

### 4. Lay out a repeated pattern in one step

```text
Put eight chairs evenly spaced around a round dining table, all facing in.
```

**Expected result:** the agent writes a single scene script that places all eight chairs at equal angles around the table, each turned to face the center. The layout lands as one change, and "same again, but shift it left" moves the whole arrangement.

## Prompting tips for Intangible MCP

- **Start with "Use Intangible to…".** Some AI apps otherwise generate an image themselves instead of building in Intangible Studio.
- **Write the brief like a shot list.** Naming the set, camera and render style gives the tightest first pass. A loose idea also works: the agent asks one round of questions (purpose, scale, priorities) before building.
- **Name framing and lens** for specific shots, for example "slow dramatic push-in, medium-close, 70mm".
- **Set aspect ratio and resolution in the request.** Renders default to 16:9; ask for vertical 9:16 or 2K in the same message.
- **Use the largest model your app offers.** Larger models keep long scene builds coherent. See [Choosing a model](https://help.intangible.ai/intangible-mcp-agents/choosing-a-model?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings).
- **Build big scenes one zone at a time.** If the agent stops partway, reply "continue"; everything placed so far is saved.

## Intangible MCP tools

Intangible MCP exposes 25 tools in five groups. The "Credits" column shows which tools spend Intangible credits.

### Projects and targeting tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `get_or_set_studio_target` | Shows or switches which open Studio tab, project and scene receive commands | No |
| `list_projects` | Lists recent projects, with name search, team filter and paging | No |
| `create_project` | Creates a new, empty Intangible project | No |
| `create_scene` | Creates a new, empty scene in the open project | No |
| `load_skill` | Loads an Intangible agent skill, such as `intangible-agent-orientation` or `intangible-scene-scripting` | No |

### Scene-building tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `get_scene_entities` | Reads the scene: objects in frame, an off-frame summary, cameras, shots and keyframes | No |
| `run_scene_script` | Runs a sandboxed TypeScript program against the live scene; the only way to modify it | No |
| `get_api` | Returns reference docs and field-tested pitfalls for the scene-script helper library | No |
| `search_asset_by_semantic` | Searches Intangible's 3D asset library by meaning and returns dimensions for fit checks | No |
| `check_knowledge_graph` | Looks up what belongs in natural and urban environments, such as forests and cities | No |
| `submit_scene_plan` | Records a plan for a complex scene before building | No |
| `delete_entities` | Deletes entities by id, only when the user asks | No |

### Shot and render tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `list_scene_image_options` | Lists image models, styles, lighting presets and the shot's current look | No |
| `set_shot_look` | Saves image model, style and lighting preset on shots | No |
| `generate_scene_image` | Renders the shots the user picks in Visualize, about 20 to 30 seconds per shot | Yes |
| `list_scene_video_options` | Lists video modes and models with cost and options | No |
| `generate_scene_video` | Generates shot video from keyframes, scene animation or an existing video; can return a credit quote first | Yes |

### Media generation tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `list_generation_models` | Lists models, accepted inputs and costs for direct generation | No |
| `generate_media` | Text-to-image, image-to-image, text-to-video, image-to-video or video-to-video, with no 3D scene needed | Yes |
| `edit_media` | Edits a shot render, for example "make it night" or "remove the chair" | Yes |
| `generate_reference_sheet` | Builds a character, environment or object reference sheet for consistency across shots | Yes |
| `view_media` | Shows canvas media and renders to the agent as image grids | No |
| `download_media` | Gets download links for the original files of renders, canvas media and generation outputs in the open project, up to 30 per call | No |

### Feedback tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `submit_feedback` | Records tester feedback | No |
| `report_learning` | Lets the agent log pitfalls and workarounds so Intangible can improve its tools | No |

## Scene scripts: how Intangible MCP builds 3D scenes as code

Intangible MCP builds scenes through `run_scene_script`, which executes a sandboxed TypeScript program against the live scene. One script with loops and math replaces dozens of individual tool calls, so procedural layouts such as a grid of desks, a row of columns or chairs evenly spaced around a table land in a single step. Scripts can take a seed, so the same seed reproduces the same scatter and follow-ups like "same again, but shift it left" stay predictable.

```typescript
// Five pillars in a row. Primitives pivot at their base, so y = 0 stands them on the ground.
const ids = [];
for (let i = 0; i < 5; i++) {
  ids.push(helpers.addPrimitive(world, {
    type: 'cylinder',
    position: [i * 2, 0, 0],
    scale: [0.3, 3, 0.3],
    name: `pillar_${i}`,
  }));
}
console.log('scene now has', query.entities().length, 'objects');
return ids;
```

The scene-script sandbox has no imports, network access or timers. Scripts get `helpers` (the Intangible scene helper library), `world`, `query` for read-back, `edit` for transforms and grouping, and `capture()`, which renders a multi-view contact sheet so the agent can check its own work. The coordinate system is Y-up, with y = 0 at ground level.

## How much does Intangible MCP cost?

Connecting to Intangible MCP is included with Intangible Explorer, Business and Enterprise plans; Explorer and Business include a free trial. The Free plan (150 credits, no card required) does not include agent access.

Within a paid plan, only five Intangible MCP tools spend credits: `generate_scene_image`, `generate_scene_video`, `generate_media`, `edit_media` and `generate_reference_sheet`. Building, reading, scripting, asset searching and downloading are free. Agents ask before rendering, and `generate_scene_video` can return a credit quote before a video job starts.

## Troubleshooting Intangible MCP

| Problem | Fix |
| --- | --- |
| Studio viewport is empty | Make sure one Studio tab is open. On large scenes, the asset search can take a couple of minutes before placement starts. |
| Agent says there's no open project or scene | Ask the agent to create a project and scene, or to list your projects, and keep that one tab open. |
| Several Studio tabs are open | Close all but the target project and name it in your message. |
| Agent made a picture instead of building | Start with "Use Intangible to…". In the Gemini app, type **@** and pick **Intangible**. |
| Agent stopped partway through | Reply "continue". Placed work is saved. Build one zone at a time. |
| Approval requested for every step | Set Intangible tools to always allow: the connector page in Claude, "Don't ask again" in Claude Code, auto-run in Cursor, "Always allow" in Gemini CLI. Perplexity and the Gemini app ask before every step, so request one zone at a time. |
| Sign-in expired or used the wrong account | Claude Code: `/mcp`. Codex: `codex mcp login intangible`. Gemini CLI: `/mcp auth intangible`. Muse Code: `muse mcp login intangible`. Other apps: disconnect and reconnect the connector. |
| Objects landed in the wrong spot | Nudge them by hand in Build mode. It's faster than re-prompting. |

**How to remove Intangible MCP:** run `claude mcp remove intangible` or `codex mcp remove intangible`; for Cursor, Muse Code and Gemini CLI, delete the `intangible` entry from the settings file; for Claude, ChatGPT, grok.com and Perplexity, delete it in connector settings.

Full list: [Intangible MCP troubleshooting and FAQ](https://help.intangible.ai/intangible-mcp-agents/troubleshooting-and-faq?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings).

## Intangible MCP FAQ

### What is the Intangible MCP server URL?

The Intangible MCP server URL is `https://mcp.intangible.ai/mcp`. It uses Streamable HTTP transport and OAuth sign-in.

### Does Intangible MCP need an API key?

No. Intangible MCP uses OAuth with dynamic client registration. Leave any client ID and secret fields blank, then approve access on the Intangible sign-in page.

### Do I need to install any 3D software to use Intangible MCP?

No. Intangible Studio runs in the browser and Intangible MCP is hosted, so no desktop app, plugins, add-ons or local installs are needed.

### Can I run Intangible MCP locally or offline?

No. Intangible MCP is a hosted, remote-only server and needs network access. MCP clients that only support local (stdio) servers can't connect.

### Which AI agents work with Intangible MCP?

Claude (web, Desktop, mobile), Claude Code, ChatGPT, Codex, Cursor in Agent mode, the Gemini app, Gemini CLI, Grok, Grok Bot, Grok Build, Perplexity, Muse and Muse Code all work with Intangible MCP, as do open models such as NVIDIA Nemotron through Grok Build, and any MCP client that supports remote servers with OAuth.

### Which Intangible plan do I need for Intangible MCP?

Intangible MCP requires an Explorer, Business or Enterprise plan. Explorer and Business include a free trial. The Free plan does not include agent access.

### Which tools in Intangible MCP cost credits?

Five tools cost credits: `generate_scene_image`, `generate_scene_video`, `generate_media`, `edit_media` and `generate_reference_sheet`. All building, reading, scripting, asset-search and download tools are free.

### Can Intangible MCP generate video?

Yes. `generate_scene_video` turns a framed shot into video from keyframes or from the shot's own 3D animation, or restyles an existing video. `generate_media` creates video from text, an image or another video with no 3D scene needed.

### Can I keep two Intangible Studio tabs open?

Keep exactly one Studio tab open. With several tabs open, the agent may target the wrong scene.

### Will an AI agent delete my Intangible scene?

Agents connected through Intangible MCP are instructed never to delete scene content unless the user asks.

### How finished are scenes built with Intangible MCP?

Agents typically get a scene most of the way there. Fine positioning, last-mile framing and small art-direction calls are usually faster by hand in Intangible Studio.

## Intangible links

- Intangible website: [intangible.ai](https://intangible.ai/?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)
- Intangible MCP page: [intangible.ai/mcp](https://intangible.ai/mcp?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)
- MCP server for AI images and video: [intangible.ai/answers/mcp-server-ai-images-video](https://intangible.ai/answers/mcp-server-ai-images-video?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)
- Intangible Studio: [studio.intangible.ai](https://studio.intangible.ai/?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)
- Intangible MCP documentation: [help.intangible.ai](https://help.intangible.ai/intangible-mcp-agents/intangible-mcp-agents?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)
- Documentation for LLMs: [help.intangible.ai/llms.txt](https://help.intangible.ai/llms.txt?utm_source=github&utm_medium=agent_directory&utm_campaign=agent_listings)
