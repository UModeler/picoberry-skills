---
name: multi-engine-3d-assets
description: Generate game-ready 3D assets with Tripo, Meshy or Hunyuan3D through the PicoBerry MCP server, then remesh, retexture, rig and animate them and export GLB, FBX or OBJ. Use when the user wants to compare 3D engines, chain post-processing on one model, or rig a character, including four-legged ones.
---

# Several 3D engines, one MCP server

PicoBerry runs Tripo, Meshy and Hunyuan3D behind one MCP server
(`https://api.picoberry.ai/mcp`) and one credit balance. Pick the engine per
call and keep working on the result with the same connection.

## Choose an engine

- `list_models(category="3d")` lists the engines the account can use and the
  credit cost of each. A free account gets two Tripo engines; a paid plan opens
  Meshy and Hunyuan3D. Error 6017 means the engine needs a paid plan.
- To compare engines for one object, generate the same prompt or image with two
  or three engines, wait for all of them, and show the user the results side by
  side before spending more.
- Multi-view input (2–4 views, ordered front, left, back, right) works with
  Tripo, Meshy 7 and Hunyuan3D 3.x through `generate_3d_from_image`.

## Chain the post-processing

Always `wait_for_asset` on each result before the next step (error 13014 means
the source is still generating; nothing is charged).

| Step | Tool | Engines (`list_models` category) |
|---|---|---|
| Remesh to a polycount | `remesh(asset_id, engine, polycount)` | `remesh`: PB Remesh, Tripo (triangles or quads), Meshy |
| New texture | `texture(asset_id, engine, prompt)` | `texture`: Tripo, Meshy |
| Rig, and optionally animate | `animate(asset_id, engine, preset)` | `animate`: PB Animation, Tripo, Meshy |
| Export | `download_asset(asset_id, format)` | GLB, FBX or OBJ; `texture_preset="unity"` for Unity |

Each step creates a new asset, so the original stays available.

## Rigging

- Tripo and Meshy rig humanoid characters. Pick presets from
  `list_animation_presets` for the same engine family.
- PB Animation (`engine="pb-rig"`, `body="humanoid" | "quadruped" | "other"`)
  also rigs four-legged and other characters. Quadrupeds are rig only for now,
  with no animation presets.

## Limits to tell the user

- Results on a free account are public under CC BY 4.0.
- Concurrent generations are capped per plan. Error 13002 lists the asset ids
  still running in `error.details.inProgressAssetIds`; wait for those first.
- Generated models are drafts; check them in the engine before shipping.
