# Intangible

Intangible's MCP server lets you build and edit 3D scenes in the user's Intangible Studio tab, then frame shots and render images and video.

- The user signs in with their Intangible account the first time a tool runs. Agent access needs an Explorer, Business or Enterprise plan.
- Exactly one Studio tab (https://studio.intangible.ai) should be open. Confirm the project with `get_or_set_studio_target` before building.
- Before the first scene task, call `load_skill('intangible-agent-orientation')` and follow it.
- For three or more objects, write one scene script with `run_scene_script`; call `get_api(include_pitfalls=true)` before the first script.
- Don't delete scene content unless the user asks.

Setup guide: https://help.intangible.ai/intangible-mcp-agents/intangible-mcp-agents
