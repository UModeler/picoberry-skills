---
name: unity-low-poly-props
description: Make textured low-poly 3D props for a Unity project with the PicoBerry MCP server. Generate from text or an image, bring each model to a triangle budget, and put the FBX with its textures and Unity .meta files into Assets/. Use when the user asks for game props, low-poly models or 3D assets for a Unity scene.
---

# Textured low-poly props for Unity with PicoBerry

## Before you start

- The PicoBerry MCP tools (`list_models`, `generate_3d_from_text`, `remesh`,
  `download_asset`, …) must be available. If they are not, tell the user to add
  the hosted server and sign in:
  `claude mcp add --transport http picoberry https://api.picoberry.ai/mcp`
  (Cursor, VS Code, Codex: add `https://api.picoberry.ai/mcp` as a remote HTTP
  MCP server). A free account works without an API key.
- Every generation spends the user's PicoBerry credits. Say what you are about
  to make before a batch, and call `get_credits` before and after it.
- On a free account, results are public under CC BY 4.0. If the user needs
  private assets, they need a paid plan.

## Steps

1. **Agree on a triangle budget** for each prop. Starting points: small
   mobile props 300–1,500 triangles, regular props 1,500–5,000, hero props
   5,000–10,000. Ask only if the project already has a budget you can't see.
2. **Pick an engine**: `list_models(category="3d")`. Use an engine the account
   can run (`paidOnly: false` on a free account) and note its `defaultCost`.
   Don't hardcode engine names; they change.
3. **Generate** one model per prop:
   `generate_3d_from_text(prompt=..., engine=...)`. Write prompts as a single
   object, for example "low-poly wooden crate, game prop, hand-painted style".
   Keep the same style words across a set so the props match. If the user gives
   a reference image, use `generate_3d_from_image` instead.
4. **Wait**: `wait_for_asset(asset_id)`. If it returns
   `stillGenerating: true`, call it again with the same id. Don't call
   `remesh`, `texture` or `animate` before the source has finished; the server
   answers error 13014 and charges nothing.
5. **Fit the budget**: if the model is over budget, call
   `remesh(asset_id, engine="pb-remesh", polycount=<budget>)` and wait for the
   new asset. PB Remesh takes 500 to 500,000. Check `list_models(category="remesh")`
   for other remesh engines.
6. **Download for Unity**:
   `download_asset(asset_id, format="fbx", texture_preset="unity", name="<prop_name>")`
   returns a short-lived URL to a .zip with the FBX, its textures split for URP
   and Built-in, and Unity .meta files. Download it right away and unzip it into
   `Assets/<Folder>/<prop_name>/`, keeping each .meta file next to its asset.
   Use FBX: Unity has no built-in GLB importer.
7. **Place it**: if a Unity MCP server is connected (MCP for Unity, Unity-MCP,
   or UModeler X 1.4.1 or later, which adds PicoBerry tools to them), place the
   prop in the open scene. Otherwise tell the user the folder path.
8. **Report** the files, triangle counts, credits spent and the license.

## Batches

Generate several props at once only up to the account's limit on generations
running at the same time. If a call fails with error 13002, nothing was started
or charged: wait for the asset ids in `error.details.inProgressAssetIds`, then
send the rest. Error 6017 means the engine needs a paid plan; pick another one
from `list_models`.

## Quality

Generated models are drafts. Look at each one before using it, regenerate the
ones that miss, and keep the prompt that worked so the rest of the set matches.
