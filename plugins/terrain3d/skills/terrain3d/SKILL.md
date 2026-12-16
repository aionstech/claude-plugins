---
name: terrain3d
description: >
  This skill should be used when the user works with Terrain3D, the Godot 4 terrain GDExtension
  (TokisanGames/Terrain3D): "add a terrain in Godot", "set up Terrain3D", "Terrain3D data directory",
  "sculpt or paint the terrain", "import a heightmap", "get the terrain height", "terrain collision",
  "raycast against Terrain3D", "Terrain3D foliage or instancer", "Terrain3D navigation", "terrain is
  white, black or checkered", "Unable to load addon script terrain_3d", "Terrain3D performance",
  or asks about any Terrain3D class such as Terrain3DData, Terrain3DMaterial or Terrain3DAssets.
metadata:
  version: "0.1.9"
  terrain3d-version: "1.1.0-stable (Godot 4.5 and later)"
---

# Terrain3D

Terrain3D is a C++ GDExtension terrain for Godot 4 (MIT license). It renders a geometry clipmap: one mesh with built-in LODs that recenters on the camera every so often, while the GPU reads heights from the heightmap. Only the **regions** that are sculpted or painted cost memory and disk space; everything outside them is flat, hidden, or shader-generated background noise with no collision.

These notes match Terrain3D 1.1.0, which needs Godot 4.5 or later. Check the official setup page (https://terrain3d.readthedocs.io/en/stable/docs/installation.html) and the release notes before trusting them for another version.

## How to answer

1. For any class, property, method or signal, look it up in `references/api.md` (generated from Terrain3D's own class docs) rather than answering from memory. Names changed across 0.9, 1.0 and 1.1.
2. For a topic, read the matching page in `references/docs/`: `user_interface.md`, `texture_prep.md`, `texture_painting.md`, `heightmaps.md`, `import_export.md`, `collision.md`, `instancer.md`, `navigation.md`, `occlusion_culling.md`, `performance.md`, `tips.md`, `troubleshooting.md`, `programming_languages.md`, `system_architecture.md`, `data_format.md`, `controlmap_format.md`, `shader_design.md`, `displacement.md`, `environment.md`, `platforms.md`. For building Terrain3D from source, link to https://terrain3d.readthedocs.io/en/stable/docs/building_from_source.html.
3. Give GDScript first. For C#, use the generated bindings (`using TokisanGames;`) described in `programming_languages.md`.

## Installing and turning it on

- Copy `addons/terrain_3d` from a **binary release** (or a source build that includes `bin/`) into the project as `res://addons/terrain_3d`. Repository source without `bin/` gives "Unable to load addon script".
- Enable it in Project Settings > Plugins, which writes `enabled=PackedStringArray("res://addons/terrain_3d/plugin.cfg")` under `[editor_plugins]` in `project.godot`. Restart the editor. The first start after installing can crash because of an engine bug; starting again fixes it.
- The extension loads from `terrain.gdextension`: Windows needs `bin/libterrain.windows.debug.x86_64.dll` for the editor and debug exports, plus `libterrain.windows.release.x86_64.dll` for release exports. An exported game closes instantly if its library is missing next to the executable.
- To upgrade: close Godot, delete `addons/terrain_3d`, then copy the new one. Don't copy over the old folder.

## Adding a terrain to a scene

1. Add a `Terrain3D` node.
2. Set `data_directory` to an empty folder. Each region is saved there as its own file; scenes that share a map share the directory.
3. Optionally save `material` (`Terrain3DMaterial`) and `assets` (`Terrain3DAssets`) as `.tres` files to reuse them.
4. Select the node to get the sculpt and paint tools and the asset dock. With no tools showing, the plugin isn't enabled or the node isn't selected.
5. Textures go in the asset dock as `Terrain3DTextureAsset`s. They must be packed as `texture_prep.md` describes (albedo + height, normal + roughness), with mipmaps, all the same size and format. Wrong packing gives a white, black or checkered terrain.

## Key ideas

- **1 pixel = 1 vertex.** `region_size` (default 256) is vertices per region side; `vertex_spacing` (default 1.0) spreads them out laterally without changing that ratio.
- **Global positions are absolute.** Every API function taking `global_position` expects world coordinates, including `vertex_spacing`. Functions that take `Rect2i` areas or region locations want descaled values; `api.md` says which.
- **Data lives in `Terrain3DData`** (`terrain.data`): regions, height, control and color maps. Edit heights with `set_height` / `set_pixel`, then call `update_maps()` so the GPU sees the change.
- **Height queries:** when X and Z are known, use `terrain.data.get_height(pos)` (raw map value) or `get_surface_height(pos)` (the rendered surface: interpolated between vertices and including the material's ground level; snapping `pos` to `vertex_spacing` makes it 4x faster). `get_height` returns `NAN` in holes and outside regions, so check with `is_nan()`. Use `get_normal(pos)` for slope. These avoid physics entirely and are much cheaper than raycasts.
- **Arbitrary rays:** `terrain.get_intersection(origin, direction)` raymarches inside regions or uses the GPU depth texture; read its caveats in `api.md`.
- **Holes** come from the control map and remove both mesh and collision.

## Collision

`Terrain3DCollision` builds static collision only inside regions. Modes (`collision_mode`):

- `Dynamic / Game` (default): built around the camera or `collision_target` at runtime, with no nodes. Fastest.
- `Dynamic / Editor`: the same, also in the editor, as visible StaticBody nodes.
- `Full / Game` and `Full / Editor`: the whole terrain at start. Uses a lot of memory on big maps.
- `Disabled`.

In Game modes a physics raycast hits the `Terrain3D` node itself; in Editor modes it hits a `StaticBody3D` child of it. `collision.md` has code that handles both. Detect the terrain with `is Terrain3D`, since printing the node shows `[Wrapped:...]`. Fast vehicles should use `Full` collision or a large `collision_radius` so they never outrun the generated area. Terrain3D recommends Jolt physics when Godot physics misbehaves.

## Cameras and multiple viewports

The clipmap and dynamic collision follow the active camera. With several cameras or viewports, call `terrain.set_camera(camera)` (every frame if needed), or set `clipmap_target` and `collision_target` to a Node3D. Collision offset from the mesh, or low-detail LODs right next to the camera, mean the wrong camera is being tracked.

## Rendering problems

- **Flicker with TAA, FSR or motion blur:** fixed in Godot 4.5+ with Terrain3D 1.0.2+ / 1.1.0+. On older versions, turn those effects off.
- **Z-fighting where water or meshes meet the terrain far away:** raise `Camera3D.near` to about 0.25.
- **Pieces vanish when the camera moves:** raise `cull_margin` when background noise rises above sculpted areas.
- **Slow startup:** usually `Full` collision on a large map, or textures saved inline in the scene as text instead of linked files.

## Foliage and objects

- `Terrain3DInstancer` (`terrain.instancer`) paints MultiMesh foliage from `Terrain3DMeshAsset`s in the asset dock. Instances are stored per region, so they move with sculpting.
- Nodes placed under a `Terrain3DObjects` node stick to the ground when the terrain is sculpted beneath them.
- Navigation meshes are baked from the terrain with the steps in `navigation.md`.

## Importing heightmaps

Use the Importer tool or `terrain.data.import_images([height, control, color], global_position, offset, scale)`. EXR or R16/raw 16-bit heightmaps keep precision; 8-bit PNGs terrace. Read `heightmaps.md` for scaling, and `import_export.md` for exporting back out. The largest image supported is 16384 × 16384.

## Debugging

Run Godot from its console executable to see Terrain3D's errors, and raise `Terrain3D.debug_level` for detailed logs (see `troubleshooting.md`). The demo scene in the release zip isolates whether a problem is the install or the project.
