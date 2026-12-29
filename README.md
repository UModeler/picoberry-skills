# PicoBerry agent skills

Agent skills for Claude Code, Codex and other coding agents that make 3D game
assets through the [PicoBerry MCP server](https://github.com/UModeler/picoberry-mcp):
textured low-poly props for Unity, and models from Tripo, Meshy or Hunyuan3D that
are remeshed, retextured, rigged and animated in one chain.

| Skill | What it does |
|---|---|
| [`unity-low-poly-props`](skills/unity-low-poly-props/SKILL.md) | Generates textured props from text or an image, brings each one to a triangle budget, and puts the FBX with its textures and Unity .meta files into `Assets/`. |
| [`multi-engine-3d-assets`](skills/multi-engine-3d-assets/SKILL.md) | Picks or compares Tripo, Meshy and Hunyuan3D per asset, then chains remesh, retexture, rig and animate, and exports GLB, FBX or OBJ. Rigs four-legged characters too (rig only for now). |

## Install

1. Connect the PicoBerry MCP server and sign in. A free account works without an
   API key and gets 1,000 credits a month.

   ```sh
   claude mcp add --transport http picoberry https://api.picoberry.ai/mcp   # then sign in from /mcp
   ```

   In Cursor, VS Code or Codex, add `https://api.picoberry.ai/mcp` as a remote
   (HTTP) MCP server. To run it locally instead, use `npx -y @picoberry/mcp-server`
   with an API key.

2. Copy the skill folders where your agent reads skills:

   ```sh
   git clone https://github.com/UModeler/picoberry-skills
   cp -r picoberry-skills/skills/* .claude/skills/     # Claude Code, this project
   cp -r picoberry-skills/skills/* .agents/skills/     # Codex, this project
   ```

3. Ask for what you need, for example *"make five low-poly market stall props for
   my Unity scene, under 2,000 triangles each"*.

## Costs and licensing

Each generation spends PicoBerry credits; the agent can read each engine's cost
with `list_models` before it spends anything. A free account gets two Tripo
engines, and what it makes is public under CC BY 4.0. A paid plan opens Meshy and
Hunyuan3D and keeps results private. See [pricing](https://picoberry.ai/pricing).

Generated models are drafts. Check them in your project before you ship.

## Related

- [PicoBerry MCP server](https://github.com/UModeler/picoberry-mcp) (MIT)
- [MCP servers for 3D generation, compared](https://picoberry.ai/mcp-servers-for-3d-generation) — written by PicoBerry, so read it as a vendor's comparison
- [UModeler X](https://unity.umodeler.com/use-cases/ai-agent-unity-scene-mcp) adds PicoBerry tools to Unity MCP servers so the agent can place props in the open scene

## License

MIT
