# Terrain3D 1.1 API reference

Generated from Terrain3D's `doc/doc_classes/*.xml`. Godot built-in types are named as-is.


## Terrain3D (inherits Node3D)

Terrain3D is a high performance, editable terrain system for Godot 4. It provides a clipmap based terrain that supports terrains from 64x64m up to 65.5x65.5km with multiple LODs, 32 textures, and editor tools for importing or creating terrains.
This class handles mesh generation, and management of the whole system. See [System Architecture](https://terrain3d.readthedocs.io/en/stable/docs/system_architecture.html) for design details.

### Properties

- `assets: Terrain3DAssets` The list of texture and mesh assets used by Terrain3D. You can optionally save this as an external `.tres` text file if you wish to share it with Terrain3D nodes in other scenes.
- `buffer_shader_override: Shader`
- `buffer_shader_override_enabled: bool = false`
- `cast_shadows: int = 1` Tells the renderer how to cast shadows from the terrain onto other objects. This sets `GeometryInstance3D.ShadowCastingSetting` in the engine.
- `clipmap_target: Node3D` The terrain clipmap mesh and lods will center itself at the position of this node. If null, or if in the editor, it will fall back to the camera position. See `set_camera`.
- `collision: Terrain3DCollision` The active `Terrain3DCollision` object.
- `collision_layer: int = 1` The physics layers the terrain lives on. Sets `CollisionObject3D.collision_layer`.
Alias for `Terrain3DCollision.layer`.
Also see `collision_mask`.
- `collision_mask: int = 1` The physics layers the physics body scans for colliding objects. Sets `CollisionObject3D.collision_mask`.
Alias for `Terrain3DCollision.mask`.
Also see `collision_layer`.
- `collision_mode: int = 1` The selected mode determines if collision is generated and how. See `Terrain3DCollision.CollisionMode` for details.
Alias for `Terrain3DCollision.mode`.
- `collision_priority: float = 1.0` The priority with which the physics server uses to solve collisions. The higher the priority, the lower the penetration of a colliding object. Sets `CollisionObject3D.collision_priority`.
Alias for `Terrain3DCollision.priority`.
- `collision_radius: int = 64` If `collision_mode` is Dynamic, this is the distance range within which collision shapes will be generated.
Alias for `Terrain3DCollision.radius`.
- `collision_shape_size: int = 16` If `collision_mode` is Dynamic, this is the size of each collision shape.
Alias for `Terrain3DCollision.shape_size`.
- `collision_target: Node3D` In dynamic mode, the terrain collision will center itself at the position of this node. If null, it will fall back to the `clipmap_target` position and failing that will use the camera position. The camera is always used in the editor. See `set_camera`.
- `color_compress_mode: int = 5` The selected `CompressMode` will be used to compress the color maps upon save, for use at runtime. Changing this will mark all of your regions as modified.
Maps can be saved on disk, stored in RAM, and stored in VRAM. Using this option will save both compressed and uncompressed maps on disk, optionally store one or both in RAM, and only one will be used in VRAM.
In the editor, the compressed map is freed from RAM and the uncompressed map is used for editing. Upon saving, the color map is compressed and both compressed and uncompressed are stored in the region file.
At runtime, the compressed color map is used in RAM and VRAM, and the uncompressed color map will be freed from RAM unless kept.
Note that compressed images cannot use set_pixel() or get_pixel(). If you wish to edit or read the pixel value of color or wetness at runtime, you must keep the uncompressed map in RAM. See `keep_uncompressed_color`.
- `cull_margin: float = 0.0` This margin is added to the vertical component of the terrain mesh bounding boxes (AABB). The terrain already sets its AABB from `Terrain3DData.get_height_range`, which is calculated while sculpting. This setting only needs to be used if the shader has expanded the terrain beyond the AABB and the terrain meshes are being culled at certain viewing angles. This might happen from using `Terrain3DMaterial.world_background` with NOISE and a height value larger than the terrain heights. This setting is similar to `GeometryInstance3D.extra_cull_margin`, but it only affects the Y axis.
- `data: Terrain3DData` This class manages loading, saving, adding, and removing of Terrain3DRegions and access to their content.
- `data_directory: String = ""` The directory where terrain data will be saved to and loaded from.
- `debug_level: int = 0` The verbosity of debug messages printed to the console. Errors and warnings are always printed. This can also be set via command line using `--terrain3d-debug=LEVEL` where `LEVEL` is one of `ERROR, INFO, DEBUG, EXTREME`. The last includes continuously recurring messages like position updates for the mesh as the camera moves around.
- `displacement_scale: float = 1.0` A global multiplier for all displaced textures. This is the maximum distance that 2 adjacent verticies can be vertically seperated by. Setting this 1.0 would mean a maximum of + 0.5m, and -0.5m deviation from the collision mesh.
Alias for `Terrain3DMaterial.displacement_scale`.
- `displacement_sharpness: float = 0.25` Adjusts the transition between textures. When set at `1.0`, the blending of displacment between textures will match the aldebo/normal blend sharpness exactly. Lower values will have a softer transition, avoiding harsh shapes, without compromising the abldeo and normal blend sharpness. If set at or very near to `0.0`, it is possible that more displaced textures can affect less displaced textures at low blend values even if not visible.
Alias for `Terrain3DMaterial.displacement_sharpness`.
- `free_editor_textures: bool = true` Frees ground textures used for editing in _ready(). These textures are used to generate the TextureArrays, so if you don't change any `Terrain3DTextureAsset` settings in game, this can be enabled. Also reloads the texture asset list in _enter_tree() in case you load scenes via code and need the textures again. Calls `Terrain3DAssets.clear_textures`.
- `gi_mode: int = 1` Tells the renderer which global illumination mode to use for the terrain mesh. This sets `GeometryInstance3D.gi_mode` in the engine.
- `instancer: Terrain3DInstancer` The active `Terrain3DInstancer` object.
- `instancer_mode: int = 1` Normal - Generates MultiMeshInstance3Ds and renders all instances as normal.
Disabled - prevents the instancer from creating any MultiMeshInstance3Ds.
Alias for `Terrain3DInstancer.mode`.
- `keep_uncompressed_color: bool = true` This prevents the uncompressed color map from being freed from RAM at runtime. This is only applicable when `color_compress_mode` is enabled. Compressed color maps cannot be read or written to with set_pixel() or get_pixel(), so you must enable this option if you wish to read or write color or wetness pixels on the uncompressed map.
Maps cannot be compressed at runtime, so if you are running with a compressed map and wish to make changes you'll have to have had this option enabled at game start, write to the uncompressed map, run `Terrain3DRegion.clear_compressed_color_map`, and run `Terrain3DData.update_maps` to change from using the compressed map to the uncompressed map in VRAM.
- `label_distance: float = 0.0` If label_distance is non-zero (try 1024-4096) it will generate and display region coordinates in the viewport so you can identify the exact region files you are editing. This setting is the visible distance of the labels. With the mouse in the viewport you can press the hotkey to toggle visibility (default `2`).
- `label_size: int = 48` Sets the font size for region labels. See `label_distance`.
- `light_target: Node3D` This sets the _light_direction and _light_color uniforms in the terrain and ocean shaders, if they are present. You can use them for light scattering, detecting if the light is above the horizon or the terrain faces the sun, etc.
- `material: Terrain3DMaterial` A custom material for Terrain3D. You can optionally save this as an external `.tres` text file if you wish to share it with instances of Terrain3D in other scenes. See `Terrain3DMaterial`.
- `mesh_lods: int = 7` The number of lods generated for the terrain meshes. Enable wireframe mode in the viewport to see them.
- `mesh_size: int = 48` The correlated size of the terrain meshes. Lod0 has `4*mesh_size + 2` quads per side. E.g. when mesh_size=8, lod0 has 34 quads to a side, including 2 quads for seams.
- `mouse_layer: int = 32` Godot supports 32 render layers. For most objects, only layers 1-20 are available for selection in the inspector. 21-32 are settable via code, and are considered reserved for editor plugins.
This variable sets the editor render layer (21-32) to be used by `get_intersection`, which the mouse cursor uses.
You may place other objects on this layer, however `get_intersection` will report intersections with them. So either dedicate this layer to Terrain3D, or if you must use all 32 layers, dedicate this one during editing or when using `get_intersection`, and then you can use it during game play.
See `get_intersection`.
- `ocean_cast_shadows: int = 0` Tells the renderer how to cast shadows from the ocean onto other objects. This sets `GeometryInstance3D.ShadowCastingSetting` in the engine.
- `ocean_cull_margin: float = 20.0` This margin is added to the vertical component of the ocean mesh bounding boxes (AABB). When you set the height of your waves in the shader, this margin should be adjusted. If it's too small, the meshes will clip at certain camera angles. If you set it too large, the renderer may have slightly more work to do. This setting is similar to `GeometryInstance3D.extra_cull_margin`, but it only affects the Y axis.
- `ocean_enabled: bool = false` Generates another clipmap mesh, which you can apply an ocean shader to and configure independently of the terrain mesh.
- `ocean_gi_mode: int = 0` Tells the renderer which global illumination mode to use for the ocean mesh. This sets `GeometryInstance3D.gi_mode` in the engine.
- `ocean_material: Material` You can assign a `StandardMaterial` here for testing, but you really need a `ShaderMaterial`. Start with the example in `addons/terrain_3d/extras/shaders/M_ocean.tres`, which you can build on. Or use any of the ocean shaders available around the internet, provided you set `skip_vertex_transform` and copy the geomorphing code from our `vertex()` shader, which will properly handle the LOD transitions on the clipmap.
- `ocean_mesh_lods: int = 7` The number of lods generated for the ocean meshes. Enable wireframe mode in the viewport to see them.
- `ocean_mesh_size: int = 32` The correlated size of the ocean meshes. Lod0 has `4*ocean_mesh_size + 2` quads per side. E.g. when ocean_mesh_size=8, lod0 has 34 quads to a side, including 2 quads for seams.
- `ocean_render_layers: int = 1` The render layers the ocean is drawn on. This sets `VisualInstance3D.layers` in the engine.
- `ocean_tessellation_level: int = 0` This setting creates up to 6 additional subdivisions of the ocean mesh below LOD0, which provides more vertices for the vertex shader if desired. You can see it in wireframe mode.
- `ocean_vertex_spacing: float = 4.0` The distance between vertices, settable up to 100. Godot units are typically considered to be meters. This laterally scales the ocean vertices on X and Z axes, but does not scale wave height.
- `physics_material: PhysicsMaterial` Applies a `PhysicsMaterial` override to the entire terrain StaticBody.
Alias for `Terrain3DCollision.physics_material` See that entry for details.
- `region_size: int = 256` The number of vertices in each region, and the number of pixels for each map in `Terrain3DRegion`. 1 pixel always corresponds to 1 vertex. `Terrain3D.vertex_spacing` laterally scales regions, but does not change the number of vertices or pixels in each.
There is no undo for this operation. However you can apply it again to reslice, as long as your data doesn't hit the maximum boundaries.
- `render_layers: int = 2147483649` The render layers the terrain is drawn on. This sets `VisualInstance3D.layers` in the engine. The defaults is layer 1 and 32 (for the mouse cursor). When you set this via code, make sure the layer for `mouse_layer` is included, or set that variable again after this so that the mouse cursor and `get_intersection` work.
- `save_16_bit: bool = false` If enabled, heightmaps are saved as 16-bit half-precision to reduce file size. Files are always loaded in 32-bit for editing. Upon save, a copy of the heightmap is converted to 16-bit for writing. It does not change what is currently in memory.
This process is lossy. 16-bit precision gets increasingly worse with every power of 2. At a height of 256m, the precision interval is .25m. At 512m it is .5m. At 1024m it is 1m. Saving a height of 1024.4m will be rounded down to 1024m.
- `show_autoshader: bool = false` Displays the area designated for use by the autoshader, which shows materials based upon slope.
Alias for `Terrain3DMaterial.show_autoshader`.
- `show_checkered: bool = false` Shows a checkerboard display using a shader rendered pattern. This is turned on if the Texture List is empty.
Note that when a blank texture slot is created, a 1k checkerboard texture is generated and stored in the texture slot. That takes VRAM. The two patterns have a slightly different scale.
Alias for `Terrain3DMaterial.show_checkered`.
- `show_colormap: bool = false` Shows the color map in the albedo channel.
Alias for `Terrain3DMaterial.show_colormap`.
- `show_contours: bool = false` Overlays contour lines on the terrain. Customize the options in the material when enabled. With the mouse in the viewport you can press the hotkey to toggle visibility (default `3`).
Alias for `Terrain3DMaterial.show_contours`.
- `show_control_angle: bool = false` Albedo shows the painted angle. Orange means 0°, Yellow 270°, Cyan 180°, Violet 90°. Or warm colors towards -Z, cool colors +Z, greens/yellows +X, reds/blues -X. Draw all angles coming from the center of a circle for a better understanding.
Alias for `Terrain3DMaterial.show_control_angle`.
- `show_control_blend: bool = false` Displays the values used to blend the textures. Blue shows the autoshader blending, red shows manually painted blending.
Alias for `Terrain3DMaterial.show_control_blend`.
- `show_control_scale: bool = false` Albedo shows the painted scale. Larger scales are more red, smaller scales are more blue. 0.5 middle grey is the default 100% scale.
Alias for `Terrain3DMaterial.show_control_scale`.
- `show_control_texture: bool = false` Albedo shows the base and overlay texture indices defined by the control map. Red pixels indicate the base texture, with brightness showing texture ids 0 to 31. Green pixels indicate the overlay texture. Yellow indicates both.
Alias for `Terrain3DMaterial.show_control_texture`.
- `show_displacement_buffer: bool = false` Alias for `Terrain3DMaterial.show_displacement_buffer`.
- `show_grey: bool = false` Albedo is set to 0.2 grey.
Alias for `Terrain3DMaterial.show_grey`.
- `show_grid: bool = false` Alias for `Terrain3DMaterial.show_region_grid`. With the mouse in the viewport you can press the hotkey to toggle visibility (default `1`).
- `show_heightmap: bool = false` Albedo is a white to black gradient depending on height. The gradient is scaled to a height of 300, so above that or far below 0 will be all white or black.
Alias for `Terrain3DMaterial.show_heightmap`.
- `show_instancer_grid: bool = false` Overlays the 32x32m instancer grid on the terrain, which shows how the instancer data is partitioned.
Alias for `Terrain3DMaterial.show_instancer_grid`.
- `show_jaggedness: bool = false` Highlights non-smooth areas of the terrain. Jagged peaks, troughs, or edges that are a bit rough with sharp angles between vertices.
Alias for `Terrain3DMaterial.show_jaggedness`.
- `show_navigation: bool = false` Displays the area designated for generating the navigation mesh.
Alias for `Terrain3DMaterial.show_navigation`.
- `show_region_grid: bool = false` Overlays the region grid on the terrain. This is more accurate than the region grid gizmo for determining where the region border is when editing. With the mouse in the viewport you can press the hotkey to toggle visibility (default `1`).
Alias for `Terrain3DMaterial.show_region_grid`.
- `show_roughmap: bool = false` Albedo is set to the roughness modification map as grey scale. Middle grey, 0.5 means no roughness modification. Black would be high gloss while white is very rough.
Alias for `Terrain3DMaterial.show_roughmap`.
- `show_slope: bool = false` Overlays slope color on the terrain. Customize the options in the material when enabled. With the mouse in the viewport you can press the hotkey to toggle visibility (default `4`).
Alias for `Terrain3DMaterial.show_slope`.
- `show_texture_albedo: bool = false` Albedo textures are shown only. Other channels are excluded.
Alias for `Terrain3DMaterial.show_texture_albedo`.
- `show_texture_ao: bool = false` Albedo is set to the painted Ambient Occlusion textures.
Alias for `Terrain3DMaterial.show_texture_ao`.
- `show_texture_height: bool = false` Albedo is set to the painted Height textures.
Alias for `Terrain3DMaterial.show_texture_height`.
- `show_texture_normal: bool = false` Albedo is set to the painted Normal textures.
Alias for `Terrain3DMaterial.show_texture_normal`.
- `show_texture_rough: bool = false` Albedo is set to the painted Roughness textures. This is different from the roughness modification map above.
Alias for `Terrain3DMaterial.show_texture_rough`.
- `show_vertex_grid: bool = false` Overlays the vertex grid on the terrain, showing where each vertex is. With the mouse in the viewport you can press the hotkey to toggle visibility (default `5`).
Alias for `Terrain3DMaterial.show_vertex_grid`.
- `tessellation_level: int = 0` Enables displacement using texture heights for additional mesh detail when set above 0. This creates up to 6 additional subdivisions of the terrain mesh below LOD0, and adds a displacement buffer configurable in the material. You can see this in wireframe mode. Set to 0 to disable displacement. See `Terrain3DMaterial.show_displacement_buffer` and look at the Displacement Buffer debug view.
- `version: String = "1.1.0-dev"` The current version of Terrain3D.
- `vertex_spacing: float = 1.0` The distance between vertices, settable up to 100. Godot units are typically considered to be meters. This laterally scales the terrain on X and Z axes.
This variable changes the global position of landscape features. A mountain peak might be at (512, 512), but with a vertex spacing of 2.0 it is now located at (1024, 1024). It retains the same height.
All Terrain3D functions with a global_position expect an absolute global value. If you would normally use `Terrain3DData.import_images` to import an image in the region at (-1024, -1024), with a vertex_spacing of 2, you'll need to import that image at (-2048, -2048) to place it in the same region.
To scale heights, export the height map and reimport it with a new height scale.

### Methods

- `bake_mesh(lod: int, filter: int = 0) -> Mesh const` Generates a static ArrayMesh for the terrain.
`lod` - Determines the granularity of the generated mesh. The range is 0-8. 4 is recommended.
`filter` - Controls how vertex Y coordinates are generated from the height map. See `Terrain3DData.HeightFilter`.
- `generate_nav_mesh_source_geometry(global_aabb: AABB, require_nav: bool = true) -> PackedVector3Array const` Generates source geometry faces for input to nav mesh baking. Geometry is only generated where there are no holes and the terrain has been painted as navigable.
`global_aabb` - If non-empty, geometry will be generated only within this AABB. If empty, geometry will be generated for the entire terrain.
`require_nav` - If true, this function will only generate geometry for terrain marked navigable. Otherwise, geometry is generated for the entire terrain within the AABB (which can be useful for dynamic and/or runtime nav mesh baking).
- `get_camera() -> Camera3D const` Returns the camera the terrain is currently tracking for position, if not overridden by `clipmap_target`. See `set_camera`.
- `get_clipmap_target_position() -> Vector3 const` Returns the position on which the terrain mesh is centered, which may be the camera or a target node. See `clipmap_target`.
- `get_collision_target_position() -> Vector3 const` Returns the position on which the terrain collision is centered, which may be the camera or a target node. See `collision_target`.
- `get_editor() -> Terrain3DEditor const` Returns the current Terrain3DEditor instance, if it has been set.
- `get_intersection(src_pos: Vector3, direction: Vector3, gpu_mode: bool = false) -> Vector3` Casts a ray from `src_pos` pointing towards `direction`, attempting to intersect the terrain. This operation is does not use physics and is not a typical raycast, so enabling collision is unnecessary. This function likely won't work if src_pos is below the terrain.

This function can operate in one of two modes selected by `gpu_mode`:
- If gpu_mode is disabled (default), it raymarches from src_pos until the terrain is intersected, up to 4000m away. This works with one function call, and can only intersect the terrain where regions exist. It is slower than gpu_mode and gets increasingly slower the farther away the terrain is, though you may not notice.

- If gpu_mode is enabled, it uses the GPU to detect the mouse. This works wherever the terrain is visible, even outside of regions, but may need to be called twice.

GPU mode places a camera at the specified point and "looks" at the terrain. It uses the depth texture to determine how far away the intersection point is. It requires the use of an editor render layer, (default 32, set with `mouse_layer`) while using this function.

The main caveats of using this mode is that the call to get_intersection() requests a viewport be drawn, but cannot wait for it to finish as there is no "await" in C++ and no force draw function in Godot. So the return value is one frame behind, and invalid on the first call. This also means the function cannot be used more than once per frame. This mode works well when used continuously, once per frame, where one frame of difference won't matter. The editor uses this mode to place the mouse cursor decal.

This mode can also be used by your plugins and games, such as a space ship firing lasers at the terrain and causing an explosion at the hit point. However if the calls aren't continuous, eg driven by the mouse, you'll need to call once to capture the viewport image, wait for it to be drawn, then call again to get the result:

```gdscript
var target_point = terrain.get_intersection(camera_pos, camera_dir, true)
await RenderingServer.frame_post_draw
target_point = terrain.get_intersection(camera_pos, camera_dir, true)
```


Possible return values:
- If the terrain is hit, the intersection point is returned.
- If there is no intersection, eg. the ray points towards the sky, it returns the maximum double float value `Vector3(3.402823466e+38F,...)`. You can check this case with this code: `if point.z > 3.4e38:`
- On error, it returns `Vector3(NAN, NAN, NAN)` and prints a message to the console.

Also see `get_raycast_result` and `Terrain3DData.get_surface_height` for alternative functions.
- `get_plugin() -> Object const` Returns the EditorPlugin Object connected to Terrain3D.
- `get_raycast_result(src_pos: Vector3, direction: Vector3, collision_mask: int = 4294967295, exclude_terrain: bool = false) -> Dictionary const` This is a helper function that creates a general physics-based raycast and returns the resulting dictionary; it's not limited to terrain use. Raycasts can only detect collision. It is used by our editor using the `on_collision` option to instance on non-terrain meshes.
Direction is added to src_pos and includes magnitude. So to run a raycast from (100, 100, 100) to the ground 100m below, direction would be (0, -110, 0) with margin.
Collision_mask has the physics layers the query will detect as a bitmask. By default, all collision layers are detected.
See [PhysicsDirectSpaceState3D.intersect_ray](https://docs.godotengine.org/en/stable/classes/class_physicsdirectspacestate3d.html#class-physicsdirectspacestate3d-method-intersect-ray) for how to interpret the resulting dictionary.
Also see `get_intersection` and `Terrain3DData.get_surface_height` for alternative functions.
- `set_camera(camera: Camera3D) -> void` Specifies the camera on which the terrain centers. It attempts to aquire the camera from the active viewport.
If the camera is instanced in a sub scene or by code, Terrain3D might not be able to find it, will issue an error, and the terrain will center at (0,0,0) causing LODs to not update until a trackable node is set.
Either specify the camera, or specify the clipmap and/or collision targets. It will use the targets first and fall back to the camera if they are null.
See `clipmap_target` and `collision_target`.
- `set_editor(editor: Terrain3DEditor) -> void` Sets the current Terrain3DEditor instance.
- `set_plugin(plugin: Object) -> void` Sets the EditorPlugin Object connected to Terrain3D.
- `snap() -> void` Queues the terrain mesh and collision to snap their positions to the target nodes on the next physics frame. Typically this only happens if the targets have moved sufficiently far. See `clipmap_target` and `collision_target`.

### Signals

- `assets_changed()` Emitted when `assets` is changed.
- `material_changed()` Emitted when `material` is changed.

### Constants and enums

- `DebugLevel.ERROR = 0` Errors and warnings always print.
- `DebugLevel.INFO = 1` Typically every function call and other important informational messages.
- `DebugLevel.DEBUG = 2` Detailed steps within functions.
- `DebugLevel.EXTREME = 3` Messages for continuous operations like snapping and editing.
- `RegionSize.SIZE_64 = 64` The region size is 64 x 64 meters, vertices, and pixels on Image maps.
- `RegionSize.SIZE_128 = 128` The region size is 128 x 128 meters, vertices, and pixels on Image maps.
- `RegionSize.SIZE_256 = 256` The region size is 256 x 256 meters, vertices, and pixels on Image maps. (default)
- `RegionSize.SIZE_512 = 512` The region size is 512 x 512 meters, vertices, and pixels on Image maps.
- `RegionSize.SIZE_1024 = 1024` The region size is 1024 x 1024 meters, vertices, and pixels on Image maps.
- `RegionSize.SIZE_2048 = 2048` The region size is 2048 x 2048 meters, vertices, and pixels on Image maps.
- `CompressMode.COMPRESS_NONE = 5` Corresponds to Godot's `Image.CompressMode.COMPRESS_MAX`
- `CompressMode.COMPRESS_S3TC = 0` An older desktop compression algorithm. Aka BC3/DXT5 or DXT1 (no alpha).
Corresponds to Godot's `Image.CompressMode.COMPRESS_MAX`
- `CompressMode.COMPRESS_BPTC = 3` A high quality desktop compression algorithm. Aka BC6.
Corresponds to Godot's `Image.CompressMode.COMPRESS_BPTC`
- `CompressMode.COMPRESS_ETC = 1` An older mobile compression algorithm.
Corresponds to Godot's `Image.CompressMode.COMPRESS_ETC`
- `CompressMode.COMPRESS_ETC2 = 2` A modern mobile compression algorithm.
Corresponds to Godot's `Image.CompressMode.COMPRESS_ETC2`
- `CompressMode.COMPRESS_ASTC = 4` The latest high quality mobile compression algorithm.
Corresponds to Godot's `Image.CompressMode.COMPRESS_ASTC`.


## Terrain3DAssetResource (inherits Resource)

Abstract base class for `Terrain3DMeshAsset` and `Terrain3DTextureAsset`.


## Terrain3DAssets (inherits Resource)

This class contains arrays of `Terrain3DTextureAsset` and `Terrain3DMeshAsset` resources. It is a savable resource, so you can save it to disk and use the same asset list in multiple scenes that use Terrain3D. The amount of data is small, so it can be saved as a git-friendly, text based .tres file or left within the scene file.

### Properties

- `mesh_list: Terrain3DMeshAsset[] = []` The list of mesh assets.
- `texture_list: Terrain3DTextureAsset[] = []` The list of texture assets.

### Methods

- `clear_textures(update: bool = false) -> void` After textures are loaded, they are combined into a TextureArray. The originals remain in VRAM and are only used if the `Terrain3DTextureAsset` settings are changed and regenerating the TextureArrays are necessary. Use this function to clear the originals if not needed. It removes all textures from the asset list, freeing them if they are not referenced by other objects.
Update will regenerate the texture arrays housing the textures drawn on the terrain. This will remove all textures and turn the terrain checkerboard.
A similar `clear_meshes` is less useful so hasn't been included. However you can do the same thing with `get_mesh_list().clear()`.
- `create_mesh_thumbnails(id: int = -1, size: Vector2i = Vector2i(512, 512), force: bool = false) -> void` Generates mesh asset preview thumbnails for the asset dock, stored within each mesh asset. Specify id -1 to generate all. By default, mesh thumbnails are not recreated if they already exist. Specify `force` to regenerate existing thumbnails.
- `get_albedo_array_rid() -> RID const` Returns the resource ID of the TextureArray generated from combining all albedo and height textures.
- `get_mesh_asset(id: int) -> Terrain3DMeshAsset const` Returns the specified Terrain3DMeshAsset resource.
- `get_mesh_count() -> int const` Returns the number of mesh assets in the list.
- `get_normal_array_rid() -> RID const` Returns the resource ID of the TextureArray generated from combining all normal and roughness textures.
- `get_texture_ao_light_affects() -> PackedFloat32Array const` Returns the array of ao light affects values each texture asset, indexed by asset id.
- `get_texture_ao_strengths() -> PackedFloat32Array const` Returns the array of AO strengths for each texture asset, indexed by asset id.
- `get_texture_asset(id: int) -> Terrain3DTextureAsset const` Returns the Terrain3DTextureAsset with the specified ID.
- `get_texture_colors() -> PackedColorArray const` Returns the array of albedo tints for each texture asset, indexed by asset id.
- `get_texture_count() -> int const` Returns the number of texture slots used.
- `get_texture_detiles() -> PackedVector2Array const` Returns the array of detiling values for each texture asset, indexed by asset id.
- `get_texture_displacements() -> PackedVector2Array const` Returns the array of displacement offset and scale values for each texture asset, indexed by asset id.
- `get_texture_normal_depths() -> PackedFloat32Array const` Returns the array of normal strengths for each texture asset, indexed by asset id.
- `get_texture_roughness_mods() -> PackedFloat32Array const` Returns the array of roughness modification values for each texture asset, indexed by asset id.
- `get_texture_uv_scales() -> PackedFloat32Array const` Returns the array of uv scale values for each texture asset, indexed by asset id.
- `save(path: String = "") -> int` Saves this texture list resource to disk, if saved as an external `.tres` or `.res` resource file.
path - specifies a directory and file name to use from now on.
- `set_mesh_asset(id: int, mesh: Terrain3DMeshAsset) -> void` Assigns the Terrain3DMeshAsset to the specified ID slot. It can be null to clear the slot. See `set_texture_asset`.
- `set_texture_asset(id: int, texture: Terrain3DTextureAsset) -> void` Adds a Terrain3DTextureAsset at the specified ID slot. The texture can be null to clear the slot, or remove it if its the last in the list. If the specified slot is full, it will be swapped with the source texture ID, or will find the next available ID.
- `update_mesh_list() -> void` Updates the internal list of meshes used by the instancer.
- `update_texture_list() -> void` Regenerates the texture arrays from the list of texture assets, which is sent to the shader.

### Signals

- `ids_swapped(type: int, old_id: int, new_id: int)` Emitted when asset IDs are swapped with the AssetType (TYPE_TEXTURE or TYPE_MESH), and old and new IDs.
- `meshes_changed()` Emitted when the mesh list is updated, which happens as a result of a `Terrain3DMeshAsset` changing.
- `textures_changed()` Emitted when this list is updated due to changes in the texture slots, or the files or settings of any `Terrain3DTextureAsset`.

### Constants and enums

- `AssetType.TYPE_TEXTURE = 0` Asset is type Terrain3DTextureAsset.
- `AssetType.TYPE_MESH = 1` Asset is type Terrain3DMeshAsset.
- `MAX_TEXTURES = 32` Hard coded maximum number of textures, with IDs in the range of 0-31. Cannot easily be expanded.
- `MAX_MESHES = 256` Limit of the maximum number of meshes. Arbitrary, easily expanded.


## Terrain3DCollision (inherits Object)

This class manages collision.

### Properties

- `layer: int = 1` The physics layers the terrain lives on. Sets `CollisionObject3D.collision_layer`. Also see `mask`.
- `mask: int = 1` The physics layers the physics body scans for colliding objects. Sets `CollisionObject3D.collision_mask`. Also see `layer`.
- `mode: int = 1` The selected mode determines if collision is generated and how. See `CollisionMode` for details.
- `physics_material: PhysicsMaterial` Applies a `PhysicsMaterial` override to the entire terrain StaticBody.
There's no ability built into Godot to change physics material parameters based on texture or any other factor. However, it might be possible to extend `PhysicsMaterial` in order to inject code into the queries. It would need references to an object position and a terrain, and then it could run `Terrain3DData.get_texture_id` based on the position and return different physics settings per texture. That would change the settings for the entire terrain for that moment.
- `priority: float = 1.0` The priority with which the physics server uses to solve collisions. The higher the priority, the lower the penetration of a colliding object. Sets `CollisionObject3D.collision_priority`.
- `radius: int = 64` If `mode` is Dynamic, this is the distance range within which collision shapes will be generated.
- `shape_size: int = 16` If `mode` is Dynamic, this is the size of each collision shape.

### Methods

- `build() -> void` Creates collision shapes and calls `update` to shape them. Calls `destroy` first, so it is safe to call this to fully rebuild collision any time.
- `destroy() -> void` Removes all collision shapes and frees any memory used.
- `get_rid() -> RID const` Returns the RID of the active StaticBody.
- `is_dynamic_mode() -> bool const` Returns true if `mode` is `Dynamic / Editor` or `Dynamic / Game`.
- `is_editor_mode() -> bool const` Returns true if `mode` is `Full / Editor` or `Dynamic / Editor`.
- `is_enabled() -> bool const` Returns true if `mode` is not `Disabled`.
- `update(region_location: Vector2i = Vector2i(2147483647, 2147483647), rebuild: bool = false) -> void` - If `mode` is Full, recalculates the specified or all existing collision shapes. Specify a `region_location` to update only that region, or omit it or use `Vector2i.MAX` to update all regions. If regions have been added or removed, set `rebuild` to true or call `build` instead. A full update can be slow.
- If `mode` is Dynamic, repositions collision shapes around the camera and recalculates ones that moved. Set `rebuild` to true to recalculate all shapes within `radius`. `region_location` is ignored. This is very fast, and can be updated at 60fps for little cost.

### Constants and enums

- `CollisionMode.DISABLED = 0` No collision shapes will be generated.
- `CollisionMode.DYNAMIC_GAME = 1` Collision shapes are generated around the camera as it moves; in game only.
- `CollisionMode.DYNAMIC_EDITOR = 2` Collision shapes are generated around the camera as it moves; in the editor and in game. Enable `View Gizmos` in the viewport menu to see them.
- `CollisionMode.FULL_GAME = 3` Collision shapes are generated for all regions in game only. One shape per region.
- `CollisionMode.FULL_EDITOR = 4` Collision shapes are generated for all regions in the editor and in game. One shape per region. This mode is necessary for some 3rd party plugins to detect the terrain using collision. Enable `View Gizmos` in the viewport menu to see the collision mesh.


## Terrain3DData (inherits Object)

Terrain3D divides all data into regions which fit on a grid in the world. These coordinates are called region locations. The map data are stored in instances of `Terrain3DRegion`, which are saved to individual files. This class manages region loading, unloading, data retreival and manipulation.

### Properties

- `color_maps: Image[] = []` An Array[Image] containing references to all of the color maps in all regions. See `Terrain3DRegion.color_map`.
- `control_maps: Image[] = []` An Array[Image] containing references to all of the control maps in all regions. See `Terrain3DRegion.control_map`.
- `height_maps: Image[] = []` An Array[Image] containing references to all of the height maps in all regions. See `Terrain3DRegion.height_map`.
- `region_locations: Vector2i[] = []` The array of all active region locations; those not marked for deletion.

### Methods

- `add_region(region: Terrain3DRegion, update: bool = true) -> int` Adds a region for sculpting and painting.
The region should already be configured with the desired location and maps before sending to this function.
Upon saving, this region will be written to a data file stored in `Terrain3D.data_directory`.
- update - regenerates the texture arrays if true. Set to false if bulk adding many regions, then true on the last one or use `update_maps`.
- `add_region_blank(region_location: Vector2i, update: bool = true) -> Terrain3DRegion` Creates and adds a blank region at the specified location. See `add_region`.
- `add_region_blankp(global_position: Vector3, update: bool = true) -> Terrain3DRegion` Creates and adds a blank region at a region location encompassing the specified global position. See `add_region`.
- `calc_height_range(recursive: bool = false) -> void` Recalculates the master height range for the whole terrain by summing the height ranges of all active regions.
Recursive mode does the same, but has each region recalculate heights from each heightmap pixel. See `Terrain3DRegion.calc_height_range`.
- `change_region_size(region_size: int) -> void` Reslices terrain data to fit the new region size. This is a destructive process for which there is no undo. However Godot does make an undo entry, which will reslice in reverse. Files on disk are not added or removed until the scene is saved.
- `do_for_regions(area: Rect2i, callback: Callable) -> void` Calls the callback function for every region within the given area. If using vertex_spacing, area values should be descaled.
The callable receives: source Terrain3DRegion, source Rect2i, dest Rect2i, (bindings)
You may wish to append .bind() to the callback to pass along variables. For instance internally this function is called when changing region size. We bind the destination Terrain3DRegion, then use do_for_regions to copy segments of source regions to segments of destination regions. See the code for change_region_size() for more.
- `dump(verbose: bool = false) -> void const` Calls `Terrain3DRegion.dump` for all regions loaded, active and inactive.
- `export_image(file_name: String, map_type: int = 0, mode: int = 0) -> int const` Exports the specified map type as one of r16/raw, exr, jpg, png, webp, res, tres.
R16 or exr are recommended for roundtrip external editing.
R16 can be edited by Krita, however you must know the dimensions and min/max before reimporting. This information is printed to the console by this function. The global height range is used for r16 if previously calculated.
Res/tres stores in Godot's native data format.
Mode specifies exporting up to 16k x 16k slices or one file per region.
- `get_color(global_position: Vector3) -> Color const` Returns the associated pixel on the color map at the requested position.  See `get_pixel`.
Returns `Color(NAN, NAN, NAN, NAN)` if the position is outside of defined regions.
- `get_color_maps_rid() -> RID const` Returns the resource ID of the generated color map Texture Array sent to the shader. Uses the active color map. See `Terrain3DRegion.get_active_color_map`.
You can use this RID with the RenderingServer to set it as a shader parameter for a sampler2DArray uniform in your own shader. See `Tips`(https://terrain3d.readthedocs.io/en/stable/docs/tips.html#using-the-generated-height-map-in-other-shaders) for an example.
- `get_control(global_position: Vector3) -> int const` Returns the associated pixel on the control map at the requested position.
Returns `4,294,967,295` aka `UINT32_MAX` if the position is outside of defined regions.
- `get_control_angle(global_position: Vector3) -> float const` Returns the angle, aka uv rotation, on the control map at the requested position. Values are fixed to 22.5 degree intervals, for a maximum of 16 angles. 360 / 16 = 22.5.
Returns `NAN` if the position is outside of defined regions.
- `get_control_auto(global_position: Vector3) -> bool const` Returns whether the autoshader is enabled on the control map at the requested position.
Returns `false` if the position is outside of defined regions.
- `get_control_base_id(global_position: Vector3) -> int const` Returns the base texture ID on the control map at the requested position. Values are 0 - 31, which matches the ID of the texture asset in the asset dock.
Returns `4,294,967,295` aka `UINT32_MAX` if the position is outside of defined regions.
- `get_control_blend(global_position: Vector3) -> float const` Returns the blend value between the base texture ID and the overlay texture ID. The value is clamped between 0.0 - 1.0 where 0.0 shows only the base texture, and 1.0 shows only the overlay texture.
Returns `NAN` if the position is outside of defined regions.
- `get_control_hole(global_position: Vector3) -> bool const` Returns whether there is a hole on the control map at the requested position.
Returns `false` if the position is outside of defined regions.
- `get_control_maps_rid() -> RID const` Returns the resource ID of the generated control map Texture Array sent to the shader. You can use this RID with the RenderingServer to set it as a shader parameter for a sampler2DArray uniform in your own shader. See `Tips`(https://terrain3d.readthedocs.io/en/stable/docs/tips.html#using-the-generated-height-map-in-other-shaders) for an example.
- `get_control_navigation(global_position: Vector3) -> bool const` Returns whether navigation is enabled on the control map at the requested position.
Returns `false` if the position is outside of defined regions.
- `get_control_overlay_id(global_position: Vector3) -> int const` Returns the overlay texture ID on the control map at the requested position. Values are 0 - 31, which matches the ID of the texture asset in the asset dock.
Returns `4,294,967,295` aka `UINT32_MAX` if the position is outside of defined regions.
- `get_control_scale(global_position: Vector3) -> float const` Returns the uv scale on the control map at the requested position. The value is rounded to the nearest 20% difference from 100%, ranging between -60% to +80%. Eg. +20% or -40%.
Returns `NAN` if the position is outside of defined regions.
- `get_height(global_position: Vector3) -> float const` Returns the height value on the heightmap at the specified position. Though this returns the data in the region, this is may not be the apparent ground level. See `get_surface_height`.
- `get_height_maps_rid() -> RID const` Returns the resource ID of the generated height map texture array sent to the shader. You can use this RID with the RenderingServer to set it as a shader parameter for a sampler2DArray uniform in your own shader. See `Tips`(https://terrain3d.readthedocs.io/en/stable/docs/tips.html#using-the-generated-height-map-in-other-shaders) for an example.
- `get_height_range() -> Vector2 const` Returns the highest and lowest heights for the sculpted terrain used to set the world AABB. See `calc_height_range`.
Any `Terrain3DMaterial.world_background` used that extends the mesh outside of this range will not change this variable. You need to set `Terrain3D.cull_margin` or the renderer will clip meshes.
- `get_maps(map_type: int) -> Image[] const` Returns an Array of Images from all regions of the specified map type.
- `get_mesh_vertex(lod: int, filter: int, global_position: Vector3) -> Vector3 const` Returns the position of a terrain vertex at a certain LOD. If the position is outside of defined regions or there is a hole, it returns `NAN` in the vector's Y coordinate.
`lod` - Determines how many heights around the given global position will be sampled. Range 0 - 8.
`filter` - Specifies how samples are filtered. See `HeightFilter`.
`global_position` - X and Z coordinates of the vertex. Heights will be sampled around these coordinates.
- `get_normal(global_position: Vector3) -> Vector3 const` Returns the terrain normal at the specified position. This function calls `get_surface_height` 3 times.
Returns `Vector3(NAN, NAN, NAN)` if the requested position is a hole or outside of defined regions.
- `get_pixel(map_type: int, global_position: Vector3) -> Color const` Returns the pixel for the map type associated with the specified position. Global position is descaled and floored to find the vertex grid coordinates.
Returns `Color(NAN, NAN, NAN, NAN)` if the position is outside of defined regions.
Note: If using `Terrain3D.color_compress_mode`, Godot `Image.set_pixel()` and `get_pixel()` do not work on compressed images and will print errors at runtime.
- `get_region(region_location: Vector2i) -> Terrain3DRegion const` Return the `Terrain3DRegion` at the specified location. This will return inactive regions marked for deletion. Check with `Terrain3DRegion.deleted`.
- `get_region_count() -> int const` Returns the number of active regions; those not marked for deletion.
- `get_region_id(region_location: Vector2i) -> int const` Returns -1 if no region or out of bounds at the given location, otherwise returns the current region id.
The region_id is the index into the TextureArrays sent to the shader, and can change at any time. Gamedevs should generally index regions by location. However, this function is useful to determine if the location is a valid region.
- `get_region_idp(global_position: Vector3) -> int const` Returns the region id at a global position. See `get_region_id`.
- `get_region_location(global_position: Vector3) -> Vector2i const` Returns the region location coordinates for the given global position.
Calculates `floori(world_to_vgrid(global_position) / region size))`. It does no data verification.
See `get_region_map_index` for bounds checking, `has_region` for checking if it exists, and `world_to_vgrid`.
- `get_region_map() -> PackedInt32Array const` Returns a fully populated 32 x 32 array. The array location contains the region id + 1, or 0, which means no region.
See `get_region_map_index`.
- `get_region_map_index(region_location: Vector2i) -> int static` Given a region location, returns the index into the region map array. See `get_region_map`.
You can use this function to quickly determine if a location is within the greater world bounds (-16,-16) to (15, 15). It returns -1 if not.
- `get_regionp(global_position: Vector3) -> Terrain3DRegion const` Returns the region at the specified global position. This will return inactive regions marked for deletion. Check with `Terrain3DRegion.deleted`.
- `get_regions_active(copy: bool = false, deep: bool = false) -> Terrain3DRegion[] const` Returns an array of active regions not marked for deletion. Each region knows its own location. See `Terrain3DRegion.location`.
- copy - returns a shallow copy of the regions; region map references are copied.
- deep - returns a deep copy of the regions; region maps are full duplicates.
- `get_regions_all() -> Dictionary const` Returns all regions in a dictionary indexed by region location. Some regions may be marked for deletion.
- `get_roughness(global_position: Vector3) -> float const` Returns the roughness modifier (wetness) on the color map alpha channel associated with the specified position. See `get_pixel`.
Returns `Color(NAN, NAN, NAN, NAN)` if the position is outside of defined regions.
- `get_surface_height(global_position: Vector3) -> float const` Returns the rendered height at the requested global position. This method starts with the raw height in the region data returned by `get_height`. It then mixes in the `ground_level` and `region_blend` values from the material if they exist. Next, if global_position is very close to a vertex the value is returned. Otherwise, this is repeated 3 more times and the final height value is interpolated. Thus it's 4x faster to snap your vertex to `Terrain3D.vertex_spacing` before calling it. This function is used for collision, navigation baking, and instancer placement.
Returns `NAN` if the requested position is a hole or outside of defined regions.
Also see `Terrain3D.get_raycast_result` and `Terrain3D.get_intersection` for alternative functions.
- `get_texture_id(global_position: Vector3) -> Vector3 const` Returns `Vector3(base texture id, overlay id, blend value)`.
Returns `Vector3(NAN, NAN, NAN)` if the position is a hole or outside of defined regions.
This is often used for playing sounds on footsteps. It's up to the gamedev to determine which is visually apparent based on shader settings.
Due to blending, it won't be pixel perfect. Try having your player controller print this value while walking around to see how the blending values look. Perhaps you'll find that the overlay texture is visible starting at a blend value of .3 to .5, otherwise the base is visible. You can also observe the control blend debug view with `Terrain3DMaterial.show_control_blend`.
Observing how this is done in The Witcher 3, there are only about 6 sounds used (snow, foliage, dirt, gravel, rock, wood), and except for wood, they are not pixel perfect. Wood is easy to do by detecting if the player is walking on wood meshes. The other 5 sounds are played when the player is in an area where the textures are blending. So it might play rock while over a dirt area. This shows pixel perfect accuracy is not important. It will still provide a seamless audio visual experience.
- `has_region(region_location: Vector2i) -> bool const` Returns true if the specified region location has an active region.
- `has_regionp(global_position: Vector3) -> bool const` Returns true if the specified global position has an active region.
- `import_images(images: Image[], global_position: Vector3 = Vector3(0, 0, 0), offset: float = 0.0, scale: float = 1.0) -> void` Imports an Image set (Height, Control, Color) into this resource. It does NOT normalize values to 0-1. You must do that using get_min_max() and adjusting scale and offset.
`images` - MapType.TYPE_MAX sized array of Images for Height, Control, Color. Images can be blank or null.
`global_position` - X,0,Z position on the region map. Valid range is `Terrain3D.vertex_spacing` * `Terrain3D.region_size` * (+/-16, +/-16).
`offset` - Add this factor to all height values, can be negative.
`scale` - Scale all height values by this factor (applied after offset).
- `is_in_slope(global_position: Vector3, slope_range: Vector2, normal: Vector3 = Vector3(0, 0, 0)) -> bool const` Returns true if the slope of the terrain at the given position is within the slope range. If normal is provided it will use that instead of querying the terrain.
- `is_region_deleted(region_location: Vector2i) -> bool const` Returns true if the region at the  location exists and is marked as deleted. Syntactic sugar for `Terrain3DRegion.deleted`.
- `is_region_modified(region_location: Vector2i) -> bool const` Returns true if the region at the location exists and is marked as modified. Syntactic sugar for `Terrain3DRegion.modified`.
- `layered_to_image(map_type: int, bounds: Rect2i = Rect2i(0, 0, 0, 0)) -> Image const` Returns an Image of the given map type that contains all regions in one large image.
Bounds allows restricting the total world space, as the largest supported Image size is 16,384 x 16,384. Disregard vertex_spacing and use descaled bounds.
If the world has multiple data islands with empty regions in between, this function will return an Image large enough to encompass all of the used regions, with blank areas in between the regions.
- `load_directory(directory: String) -> void` Loads all of the Terrain3DRegion files found in the specified directory. Then it rebuilds all map arrays.
- `load_region(region_location: Vector2i, directory: String, update: bool = true) -> void` Loads the specified region location file.
- update - rebuild maps if true.
- `remove_region(region: Terrain3DRegion, update: bool = true) -> void` Marks the specified region as deleted. This deactivates it so it won't render it on screen once maps are updated, unless marked not deleted. The file will be deleted from disk upon saving.
- `remove_regionl(region_location: Vector2i, update: bool = true) -> void` Removes the region at the specified location. See `remove_region`.
- `remove_regionp(global_position: Vector3, update: bool = true) -> void` Removes the region at the specified global_position. See `remove_region`.
- `save_directory(directory: String) -> void` This saves all active regions into the specified directory.
- `save_region(region_location: Vector2i, directory: String = "", save_16_bit: bool = false, color_compress_mode: int = 5) -> void` Saves the specified active region to the directory. See `Terrain3DRegion.save`.
- region_location - the region to save.
- 16_bit - converts the edited 32-bit heightmap to 16-bit. This is a lossy operation.
- color_compression_mode - compresses the color map with the selected mode.
- `set_color(global_position: Vector3, color: Color) -> void` Sets the color on the color map pixel associated with the specified position. See `set_pixel` for important information.
- `set_control(global_position: Vector3, control: int) -> void` Sets the value on the control map pixel associated with the specified position. See `set_pixel` for important information.
- `set_control_angle(global_position: Vector3, degrees: float) -> void` Sets the angle, aka uv rotation, on the control map at the requested position. Values are rounded to the nearest 22.5 degree interval, for a maximum of 16 angles. 360 / 16 = 22.5.
See `set_pixel` for important information.
- `set_control_auto(global_position: Vector3, enable: bool) -> void` Sets if the material should render the autoshader or manual texturing on the control map at the requested position.
See `set_pixel` for important information.
- `set_control_base_id(global_position: Vector3, texture_id: int) -> void` Sets the base texture ID on the control map at the requested position. Values are clamped to 0 - 31, matching the ID of the texture asset in the asset dock.
See `set_pixel` for important information.
- `set_control_blend(global_position: Vector3, blend_value: float) -> void` Sets the blend value between the base texture ID, and the overlay texture ID. The value is clamped between 0.0 - 1.0 where 0.0 shows only the base texture, and 1.0 shows only the overlay texture.
See `set_pixel` for important information.
- `set_control_hole(global_position: Vector3, enable: bool) -> void` Sets if a hole should be rendered on the control map at the requested position. See `set_pixel` for important information.
- `set_control_navigation(global_position: Vector3, enable: bool) -> void` Sets if navigation generation is enabled on the control map at the requested position. See `set_pixel` for important information.
- `set_control_overlay_id(global_position: Vector3, texture_id: int) -> void` Sets the overlay texture ID on the control map at the requested position. Values are clamped to 0 - 31, matching the ID of the texture asset in the asset dock.
See `set_pixel` for important information.
- `set_control_scale(global_position: Vector3, percentage_modifier: float) -> void` Sets the uv scale on the control map at the requested position. The value is rounded to the nearest 20% difference from 100%, ranging between -60% to +80%.
See `set_pixel` for important information.
- `set_height(global_position: Vector3, height: float) -> void` Sets the height value on the heightmap at the specified position. See `set_pixel` for important information. Also see `get_height`.
- `set_pixel(map_type: int, global_position: Vector3, pixel: Color) -> void` Sets the pixel for the map type associated with the specified position. Global position is descaled and floored to find the vertex grid coordinates. This method is fine for setting a few pixels, but if you wish to modify thousands of pixels quickly, you should get the region and use `Terrain3DRegion.get_map`, then edit the images directly. See Technical Tips.
After setting pixels you need to call `update_maps`. You may also need to regenerate collision if you don't have dynamic collision enabled.
Note: If using `Terrain3D.color_compress_mode`, Godot `Image.set_pixel()` and `get_pixel()` do not work on compressed images and will print errors at runtime.
- `set_region_deleted(region_location: Vector2i, deleted: bool) -> void` Marks a region as deleted. It will stop displaying when maps are updated. The file will be removed on save.
- `set_region_modified(region_location: Vector2i, modified: bool) -> void` Sets the region as modified. It will be written to disk when saved. Syntactic sugar for `Terrain3DRegion.modified`.
- `set_roughness(global_position: Vector3, roughness: float) -> void` Sets the roughness modifier (wetness) on the color map alpha channel associated with the specified position. See `set_pixel` for important information.
- `update_maps(map_type: int = 3, all_regions: bool = true, generate_mipmaps: bool = false) -> void` Regenerates the region map and the TextureArrays that combine the requested map types. This function needs to be called after editing any of the maps.
By default, this function rebuilds all maps for all regions.
- map_type - Regenerate only maps of this type.
- all_regions - Regenerate all regions if true, otherwise only those marked with `Terrain3DRegion.edited`.
- generate_mipmaps - Regenerate mipmaps if map_type is color or all (max), for the regions specified above. This can also be done on individual regions before calling this function with `region.get_color_map().generate_mipmaps()`.
For frequent editing, rather than enabling all_regions, it is more optimal to only update changed regions as follows:

```gdscript
terrain.data.set_height(global_position, 10.0)
var region:Terrain3DRegion = terrain.data.get_regionp(global_position)
region.set_edited(true)
terrain.data.update_maps(Terrain3DRegion.TYPE_HEIGHT, false)
region.set_edited(false)
```
- `vgrid_to_pixelv(vgrid: Vector2i) -> Vector2i const` Returns the Image map pixel position for the given descaled vertex grid coordinates.
Calculates `posmod(vgrid, region_size)`.
- `world_to_pixelv(global_position: Vector3) -> Vector2i const` Returns the Image map pixel position for the given global position.
Calculates `vgrid_to_pixelv(world_to_vgrid(global_position))`.
See `vgrid_to_pixelv` and `world_to_vgrid`.
- `world_to_vgrid(global_position: Vector3) -> Vector2i const` Returns the descaled vertex grid for the given global position.
Calculates `floor(global_position / vertex_spacing)`.

### Signals

- `color_maps_changed()` Emitted when the color maps array is regenerated.
- `control_maps_changed()` Emitted when the control maps array is regenerated.
- `height_maps_changed()` Emitted when the height maps array is regenerated.
- `maps_changed()` Emitted when the region map or any map array has been regenerated.
- `maps_edited(edited_area: AABB)` This signal is emitted whenever the editor (`Terrain3DEditor`) is used to:
- add or remove a region
- alter a region map with a brush tool
- undo or redo any of the above operations
The parameter contains the axis-aligned bounding box of the area edited.
- `region_map_changed()` Emitted when the region map is regenerated.

### Constants and enums

- `HeightFilter.HEIGHT_FILTER_NEAREST = 0` Samples the height map at the exact coordinates given.
- `HeightFilter.HEIGHT_FILTER_MINIMUM = 1` Samples (1 << lod) * 2 heights around the given coordinates and returns the lowest.
- `ExportMode.EXPORT_SLICES = 0` The terrain is exported in up to 16k slices, as many as are needed.
- `ExportMode.EXPORT_REGIONS = 1` The terrain is exported as one Image per region. Filenames receive the region coordinates as a suffix, e.g. -01_03.exr
- `REGION_MAP_SIZE = 32` Hard coded number of regions on a side. The total number of regions is this squared.


## Terrain3DEditor (inherits Object)

This class handles all of the sculpting and painting operations for Terrain3D.

### Methods

- `apply_undo(data: Dictionary) -> void` Undo the previous changes, with the provided data. Used by Godot, not gamedevs.
- `backup_region(region: Terrain3DRegion) -> void` Adds a region to the currently pending operation undo snapshot. `is_operating` must be true.
- `get_operation() -> int const` Returns the current selected tool operation (eg. add, subtract).
- `get_terrain() -> Terrain3D const` Returns the instance of Terrain3D this class is conneced to.
- `get_tool() -> int const` Returns the current tool selected in the editor plugin.
- `is_operating() -> bool const` Returns true if currently in the middle of a brushing operation.
- `operate(position: Vector3, camera_direction: float) -> void` Start brushing.
- `set_brush_data(data: Dictionary) -> void` Sets all brush settings used in the editor plugin. It uses these parameters, if available:
- brush:Array{Image, Texture2D}
- Expands to brush_image, brush_image_size, and brush_texture
- size:float
- strength:float
- mouse_pressure:float
- height:float
- color:Color
- roughness:float
- enable_texture:bool
- texture_filter:bool
- asset_id:int
- margin:float
- slope:Vector2
- enable_angle:bool
- dynamic_angle:bool
- angle:float
- enable_scale:bool
- scale:float
- auto_regions:bool
- align_to_view:bool
- gamma:float
- brush_spin_speed:float
- gradient_points:{Vector3, Vector3}
Also see `Terrain3DInstancer.add_instances` and `Terrain3DInstancer.remove_instances` for additional parameters used by the instancer.
- `set_operation(operation: int) -> void` Sets the tool operation used in the editor plugin.
- `set_terrain(terrain: Terrain3D) -> void` Sets the instance of Terrain3D this class is connected to.
- `set_tool(tool: int) -> void` Sets the tool selected in the editor plugin.
- `start_operation(position: Vector3) -> void` Begin a sculpting or painting operation. Prepares to create an undo/redo commit.
- `stop_operation() -> void` End a sculpting or painting operation. Commits any regions marked with `Terrain3DRegion.edited` in the undo/redo system and clears that flag.

### Constants and enums

- `Operation.ADD = 0` Additive operations.
- `Operation.SUBTRACT = 1` Subtractive operations.
- `Operation.REPLACE = 2` Replacing operations.
- `Operation.AVERAGE = 3` Averaging operations.
- `Operation.GRADIENT = 4` Gradient operations.
- `Operation.OP_MAX = 5` The number of elements in this enum.
- `Tool.SCULPT = 1`
- `Tool.HEIGHT = 2` Sculpt heights.
- `Tool.TEXTURE = 3` Paint textures.
- `Tool.COLOR = 4` Paint on the color map.
- `Tool.ROUGHNESS = 5` Paint a roughness modifier, aka wetness.
- `Tool.ANGLE = 10` Paint textures rotated by an angle.
- `Tool.SCALE = 11` Paint textures scaled by a value.
- `Tool.AUTOSHADER = 6` Paint where the shader automatically textures.
- `Tool.HOLES = 7` Paint where vertices will be invalidated to leave holes.
- `Tool.NAVIGATION = 8` Paint where navigation will be generated.
- `Tool.INSTANCER = 9` Paint MultiMesh instances on the ground.
- `Tool.REGION = 0` Add/remove regions.
- `Tool.TOOL_MAX = 12` The number of elements in this enum.


## Terrain3DInstancer (inherits Object)

This class places mesh instances defined in the Terrain3D asset dock into MultiMeshInstance3Ds on the ground.
Data is currently stored in `Terrain3DRegion.instances` and loaded into MultiMeshInstances, which are attached to the scene tree and managed by this class.
**The methods available for adding instances are:**
- `add_transforms` - Accepts your list of transforms and parses them by region and cell location and stores in our data storage. Recommended for general API instancing.
- `add_multimesh` - Pulls the transforms out of your MultiMesh and calls add_transforms.
- `add_instances` - A feature rich function designed for hand editing via Terrain3DEditor.
- Creating your own instance data and inserting it directly into `Terrain3DRegion.instances`. It's not difficult to do this in GDScript, but a thorough understanding of the C++ code in this class is recommended.
**The methods available for removing instances are:**
- `remove_instances` - Like add_instances, this is can be used procedurally but is designed for hand editing.
- `clear_by_mesh`, `clear_by_location` - To erase large sections of instances.
- Editing `Terrain3DRegion.instances` directly.
After modifying region data, run `update_mmis` to rebuild the MultiMeshInstance3Ds.
**Read More:**
- **Tutorial:** [Foliage Instancing](https://terrain3d.readthedocs.io/en/stable/docs/instancer.html)
- **Godot Reference:** `MultiMesh`(https://docs.godotengine.org/en/stable/classes/class_multimesh.html)

### Properties

- `mode: int = 1` Normal - Generates MMIs and renders  all instances as normal.
Disabled - prevents the instancer from creating any MultiMeshInstance3Ds.

### Methods

- `add_instances(global_position: Vector3, params: Dictionary) -> void` Used by Terrain3DEditor to place instances within the brush radius (size). In addition to the brush position, it also uses the following parameters if available, which are all set in the editor via tool_settings.gd.
- asset_ids:Array[int]
- size:float
- strength:float
- fixed_scale:float
- random_scale:float
- fixed_spin:float
- random_spin:float
- fixed_tilt:float
- random_tilt:float
- align_to_normal:bool
- height_offset:float
- random_height:float
- vertex_color:Color
- random_hue:float
- random_darken:float
- slope:Vector2
- on_collision:bool
- raycast_height:float
- `add_multimesh(mesh_id: int, multimesh: MultiMesh, transform: Transform3D = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0), update: bool = true) -> void` Allows procedural placement of meshes, or importing from another MultiMeshInstancer placement tool. The specified mesh_id should already be setup as a `Terrain3DMeshAsset` in the asset dock. This function extracts the instance transforms and colors from a multimesh and passes it to `add_transforms`.
Update will regenerate the MultiMeshInstances. Disable for bulk adding, then call at the end.
- `add_transforms(mesh_id: int, transforms: Transform3D[], colors: PackedColorArray = PackedColorArray(), update: bool = true) -> void` Allows procedural placement of meshes. The mesh_id should already be setup as a `Terrain3DMeshAsset` in the asset dock. You provide the array of Transform3Ds and optional Colors, which will be parsed into our data storage.
This function adds the `Terrain3DMeshAsset.height_offset` to the transform along its local Y axis.
Update will regenerate the MultiMeshInstances. Disable for bulk adding, then call at the end.
- `append_location(region_location: Vector2i, mesh_id: int, transforms: Transform3D[], colors: PackedColorArray, update: bool = true) -> void` Appends new transforms to the existing data within a region location. The mesh_id should already be setup as a `Terrain3DMeshAsset` in the asset dock.
Update will regenerate the MultiMeshInstances. Disable for bulk adding, then call at the end.
- `append_region(region: Terrain3DRegion, mesh_id: int, transforms: Transform3D[], colors: PackedColorArray, update: bool = true) -> void` Appends new transforms to the existing data within a region location. The mesh_id should already be setup as a `Terrain3DMeshAsset` in the asset dock.
Update will regenerate the MultiMeshInstances. Disable for bulk adding, then call at the end.
- `clear_by_location(region_location: Vector2i, mesh_id: int) -> void` Removes all instancer data and MultiMeshInstance nodes attached to the tree for the specified region location and mesh id.
- `clear_by_mesh(mesh_id: int) -> void` Removes all instancer data and MultiMeshInstance nodes attached to the tree for all regions for the specified mesh id.
- `clear_by_region(region: Terrain3DRegion, mesh_id: int) -> void` Removes all instancer data and MultiMeshInstance nodes attached to the tree for the specified region and mesh id.
- `get_closest_mesh_id(global_position: Vector3) -> int const` Returns the mesh instance ID closest to the specified global position on the ground.
- `is_enabled() -> bool const` Returns true if `mode` is not disabled.
- `remove_instances(global_position: Vector3, params: Dictionary) -> void` Terrain3DEditor uses this to randomly remove instances within the indicated brush position and radius (size). It uses these parameters if available, which are all set in the editor via tool_settings.gd:
- asset_ids:Array[int]
- modifier_shift:bool
- size:float
- strength:float
- slope:Vector2
- on_collision:bool
- raycast_height:float
- `swap_ids(src_id: int, dest_id: int) -> void` Swaps the ID of two meshes without changing the mesh instances on the ground.
- `update_mmis(mesh_id: int = -1, region_location: Vector2i = Vector2i(2147483647, 2147483647), rebuild_all: bool = false) -> void` Queues a request to rebuild the MMIs for the specified IDs and regions on the next RenderingServer.frame_pre_draw signal. This is safe to call multiple times per frame and it will de-duplicate and do the most general requests. So if you first call it for region (0,0), mesh 52, then later in the frame ask for all regions, mesh 52, it will do only the latter.
- mesh_id - rebuild MMIs for this mesh id. Use `-1` for all IDs.
- region_location - rebuild MMIs for this region. Use `Vector2i.MAX` for all regions.
- rebuild_all - destroy all MMIs first before rebuilding.
- `update_transforms(aabb: AABB) -> void` Reviews all existing instance transforms within an AABB and adjusts their heights to match the terrain.

### Constants and enums

- `InstancerMode.NORMAL = 1` Create MultiMeshInstance3Ds and render instances as normal.
- `InstancerMode.DISABLED = 0` Disables creation of MultiMeshInstance3Ds and instances.


## Terrain3DMaterial (inherits Resource)

A custom shader material resource for Terrain3D.

This class handles options for both the built-in shader and any custom override shader. It collects compiled texture data from the other classes and sends all of it to the shader via the RenderingServer.
It is a savable resource, so you can save it to disk and use the same material settings in multiple scenes that use Terrain3D. The amount of data is small, assuming you have saved your shader parameter textures to disk, so it can be saved as a git-friendly, text based .tres file or left within the scene file.
While it does mimic some of the functionality of ShaderMaterial, it does not derive from any of the Godot Material classes. It will fail any `is Material` checks. It is a `Resource`.
Inspector settings above `Custom Shader` and `shader_override` are used to determine what code is used in the current shader. Inspector settings in `Shader Uniforms` are the public uniforms (not prefaced with `_`) available in the current shader.

### Properties

- `_shader_parameters: Dictionary = {}` This private dictionary stores all of the shader parameters in the resource. It is not a cache.
- `auto_shader_enabled: bool = false` Enables selecting two texture IDs that will automatically be applied to the terrain based upon slope.
- `buffer_shader_override: Shader` If buffer_shader_override_enabled is true and this Shader is valid, the displacement buffer material will use this custom shader code. If this is blank when you enable the override, the system will generate a shader with the current settings. A visual shader will also work here. However we only generate a text based shader so currently a visual shader needs to be constructed with the base code before it can work.
- `buffer_shader_override_enabled: bool = false` Enables use of the `buffer_shader_override` shader code. Generates default code if shader_override is blank.
- `displacement_scale: float = 1.0` A global multiplier for all displaced textures. This is the maximum distance that 2 adjacent verticies can be vertically seperated by. Setting this 1.0 would mean a maximum of + 0.5m, and -0.5m deviation from the collision mesh.
- `displacement_sharpness: float = 0.5` Adjusts the transition between textures. When set at `1.0`, the blending of displacment between textures will match the aldebo/normal blend sharpness exactly. Lower values will have a softer transition, avoiding harsh shapes, without compromising the abldeo and normal blend sharpness. If set at or very near to `0.0`, it is possible that more displaced textures can affect less displaced textures at low blend values even if not visible.
- `dual_scaling_enabled: bool = false` Enables selecting one texture ID that will have multiple scales applied based upon camera distance. Use it for something like a rock texture so up close it will be nicely detailed, and far away mountains can be covered in the same rock texture without looking tiled. The two blend together at a specified distance.
- `macro_variation_enabled: bool = false` Allows you to add a couple of noise patterns at different scales and colors to add variation to your terrain to avoid tiled textures.
- `max_regions: int = 1024` This limits the material to rendering the first X number of regions that are loaded. Region order is not stable. It does not reduce VRAM. Regions loaded beyond this number are still present in memory, VRAM, and on disk, they just don't render. This is used to reduce uniform buffer consumption on mobile apps and web for mobile. Set to the minimum number of regions you need, keep your region count low (64-256), and test a variety of devices to ensure your target audience can render textures on the terrain.
- `output_albedo: bool = true` Enables the Albedo, aka Base Color or Diffuse, output channel in the shader.
- `output_ambient_occlusion: bool = true` Enables the Ambient Occlusion output channel in the shader.
- `output_normal_map: bool = true` Enables the Normal Map output channel in the shader.
- `output_roughness: bool = true` Enables the Roughness output channel in the shader.
- `output_specular: bool = true` Enables the Specular output channel in the shader.
- `projection_enabled: bool = false` Enables textures to be projected vertically when placed on slopes above 45 degrees. This is useful for mapping textures on cliff faces without stretching, even though the polygons are stretched.
- `shader_override: Shader` If shader_override_enabled is true and this Shader is valid, the material will use this custom shader code. If this is blank when you enable the override, the system will generate a shader with the current settings. So if you have a debug view enabled, the generated shader will have all of that code. A visual shader will also work here. However we only generate a text based shader so currently a visual shader needs to be constructed with the base code before it can work.
- `shader_override_enabled: bool = false` Enables using the `shader_override` shader. An editable shader is generated from the current one if shader_override is blank.
The inspector settings above this group determine the code that is used in the current shader. The settings below are uniforms for the current shader.
- `show_autoshader: bool = false` Displays the area designated for use by the autoshader, which shows materials based upon slope.
- `show_checkered: bool = false` Shows a checkerboard display using a shader rendered pattern. This is turned on if the Texture List is empty.
Note that when a blank texture slot is created, a 1k checkerboard texture is generated and stored in the texture slot. That takes VRAM. The two patterns have a slightly different scale.
- `show_colormap: bool = false` Shows the color map in the albedo channel.
- `show_contours: bool = false` Overlays contour lines on the terrain. Customize the options in the material when enabled. With the mouse in the viewport you can press the hotkey to toggle visibility (default `3`).
- `show_control_angle: bool = false` Albedo shows the painted angle. Orange means 0°, Yellow 270°, Cyan 180°, Violet 90°. Or warm colors towards -Z, cool colors +Z, greens/yellows +X, reds/blues -X. Draw all angles coming from the center of a circle for a better understanding.
- `show_control_blend: bool = false` Displays the values used to blend the textures. Blue shows the autoshader blending, red shows manually painted blending.
- `show_control_scale: bool = false` Albedo shows the painted scale. Larger scales are more red, smaller scales are more blue. 0.5 middle grey is the default 100% scale.
- `show_control_texture: bool = false` Albedo shows the base and overlay texture indices defined by the control map. Red pixels indicate the base texture, with brightness showing texture ids 0 to 31. Green pixels indicate the overlay texture. Yellow indicates both.
- `show_displacement_buffer: bool = false` Shows the resulting displacement buffer vertex differential from 0. Black matches collision exactly. Green shows extrusions, Red for depressions into the terrain.
- `show_grey: bool = false` Albedo is set to 0.2 grey.
- `show_heightmap: bool = false` Albedo is a white to black gradient depending on height. The gradient is scaled to a height of 300, so above that or far below 0 will be all white or black.
- `show_instancer_grid: bool = false` Overlays the 32x32m instancer grid on the terrain, which shows how the instancer data is partitioned.
- `show_jaggedness: bool = false` Highlights non-smooth areas of the terrain. Jagged peaks, troughs, or edges that are a bit rough with sharp angles between vertices.
- `show_navigation: bool = false` Displays the area designated for generating the navigation mesh.
- `show_region_grid: bool = false` Overlays the region grid on the terrain. This is more accurate than the region grid gizmo for determining where the region border is when editing. With the mouse in the viewport you can press the hotkey to toggle visibility (default `1`).
- `show_roughmap: bool = false` Albedo is set to the roughness modification map as grey scale. Middle grey, 0.5 means no roughness modification. Black would be high gloss while white is very rough.
- `show_slope: bool = false` Overlays slope color on the terrain. Customize the options in the material when enabled. With the mouse in the viewport you can press the hotkey to toggle visibility (default `4`).
- `show_texture_albedo: bool = false` Albedo textures are shown only. Other channels are excluded.
- `show_texture_ao: bool = false` Albedo is set to the painted Ambient Occlusion textures.
- `show_texture_height: bool = false` Albedo is set to the painted Height textures.
- `show_texture_normal: bool = false` Albedo is set to the painted Normal textures.
- `show_texture_rough: bool = false` Albedo is set to the painted Roughness textures. This is different from the roughness modification map above.
- `show_vertex_grid: bool = false` Overlays the vertex grid on the terrain, showing where each vertex is. With the mouse in the viewport you can press the hotkey to toggle visibility (default `5`).
- `texture_filtering: int = 0` Sets how the renderer should filter textures. See `TextureFiltering` for options.
- `world_background: int = 1` Sets how the mesh outside of defined regions behave. See `WorldBackground` for options.

### Methods

- `get_buffer_material_rid() -> RID const` Returns the RID of the displacement buffer material used with the Rendering Server. This is set per instance of this class.
- `get_buffer_shader_rid() -> RID const` Returns the RID of the displacement buffer shader used with the Rendering Server.
- `get_material_rid() -> RID const` Returns the RID of the material used with the Rendering Server. This is set per instance of this class.
- `get_shader_param(name: StringName) -> Variant const` Retrieve a parameter from the active shader (built-in or override shader).
- `get_shader_rid() -> RID const` Returns the RID of the built in shader used with the Rendering Server. This is different from any shader override which has its own RID.
- `save(path: String = "") -> int` Saves this material resource to disk, if saved as an external `.tres` or `.res` resource file.
path - specifies a directory and file name to use from now on.
- `set_shader_param(name: StringName, value: Variant) -> void` Set a parameter in the active shader (built-in or override shader).
- `update(flags: int = 0) -> void` Sends uniform values to the shader. See `UpdateFlags` for options.

### Constants and enums

- `WorldBackground.NONE = 0` Outside of the defined regions, hide the mesh.
- `WorldBackground.FLAT = 1` Outside of the defined regions, show a flat terrain.
- `WorldBackground.NOISE = 2` Outside of the defined regions, generate visual-only hills.
- `RegionMaximum.MAX_REGIONS_64 = 64` Renders only the first 64 regions that are loaded.
- `RegionMaximum.MAX_REGIONS_128 = 128` Renders only the first 128 regions that are loaded.
- `RegionMaximum.MAX_REGIONS_256 = 256` Renders only the first 256 regions that are loaded.
- `RegionMaximum.MAX_REGIONS_512 = 512` Renders only the first 512 regions that are loaded.
- `RegionMaximum.MAX_REGIONS_1024 = 1024` Renders only the first 1024 regions that are loaded.
- `TextureFiltering.LINEAR_ANISOTROPIC = 0` Textures are filtered using a blend of 4 adjacent pixels, with anisotropic filtering which improves the sharpness of distant terrain off axis from the camera. Use this for most cases for high quality renders.
- `TextureFiltering.LINEAR = 1` Textures are filtered using a blend of 4 adjacent pixels. Use this for most cases for high quality renders.
- `TextureFiltering.NEAREST_ANISOTROPIC = 2` Textures are filtered using the nearest pixel only with anisotropic filtering which improves the sharpness of distant terrain off axis from the camera. It is faster than LINEAR, but the texture will look pixelated. Use this for a low-poly look, with a very low uv_scale.
- `TextureFiltering.NEAREST = 3` Textures are filtered using the nearest pixel only. It is faster than LINEAR, but the texture will look pixelated. Use this for a low-poly look, with a very low uv_scale.
- `UpdateFlags.UNIFORMS_ONLY = 0` Non-texture array values are assigned to the shader. This is the default and is always done.
- `UpdateFlags.TEXTURE_ARRAYS = 1` The ground texture arrays are assigned to the shader, along with the values in `UNIFORMS_ONLY`.
- `UpdateFlags.REGION_ARRAYS = 2` The region data texture arrays are assigned to the shader, along with the values in `UNIFORMS_ONLY`.
- `UpdateFlags.UPDATE_ARRAYS = 3` Values in `TEXTURE_ARRAYS` and `REGION_ARRAYS` are assigned to the shader.
- `UpdateFlags.FULL_REBUILD = 7` The shader is rebuilt, then all values in `UPDATE_ARRAYS` are assigned to the shader.


## Terrain3DMeshAsset (inherits Terrain3DAssetResource)

This class manages meshes used for instancing. There are two broad types of meshes it can host.
1. Generated Texture Card - this class will generate a QuadMesh. The typical use for this is to create a material in the override material, place a 2D grass texture in the `albedo texture` slot, and enable alpha scissor. This will generate low poly grass.
2. Scene File - you can provide your own mesh in a scene file, which is specifically a PackedScene (.tscn, .scn, .glb, .fbx, etc). You can override the material if desired. MultiMeshes only support one mesh object, so complex objects like tree trunks and leaves, or a door frame and door either need to be combined into one object with multiple materials, or placed by another method. The system will look for MeshInstance3D nodes in the file to use as Levels of Detail (LODs). Ideally they have suffixes like `LOD0`, `LOD1`. We support up to 10 LODs, but recommend no more than 4.
**Read More:**
- **Tutorial:** [Foliage Instancing](https://terrain3d.readthedocs.io/en/stable/docs/instancer.html)
- **Godot Reference:** `MultiMesh`(https://docs.godotengine.org/en/stable/classes/class_multimesh.html), `MultiMeshInstance3D`(https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html#class-meshinstance3d)

### Properties

- `cast_shadows: int = 1` Tells the renderer how to cast shadows from this mesh asset onto the terrain and other objects. This sets `GeometryInstance3D.cast_shadow` on all MultiMeshInstances used by this mesh.
- `density: float = 0.0` Density is used to set the approximate default spacing between instances based on the size of the mesh. When painting meshes on the terrain, mesh density is multiplied by brush strength.
This value is not tied to any real world unit. It is calculated as `10.f / mesh->get_aabb().get_volume()`, then clamped to a sane range. If the calculated amount is inappropriate, increase or decrease it here.
- `enabled: bool = true` If enabled, MultiMeshInstance3Ds will be generated for this mesh asset.
- `fade_margin: float = 0.0` If > 0, sets `GeometryInstance3D.fade_mode = self`, sets this margin in `GeometryInstance3D.visibility_range_begin_margin` and `GeometryInstance3D.visibility_range_end_margin` and adjusts the ranges to allow fading between lods.
Limited to the smaller of half the distance between LOD0 and LOD1, or 64m.
- `generated_faces: int = 2` Select if you want the generated texture card to have a single QuadMesh, 2 meshes rotated 90° in a cross, or 3 rotated at 60°.
- `generated_size: Vector2 = Vector2(1, 1)` Sets the base size of the QuadMesh texture card. Increasing this size will expand from bottom, not the middle.
- `generated_type: int = 0` If enabled, this mesh asset will be set to a generated QuadMesh to be used as a texture card.
- `height_offset: float = 0.0` Vertically offsets the origin point of the mesh asset. For example, if you have a 2 meter diameter rock with the mesh origin point in the center, but you want all rocks to be sitting on the ground, you could enter 1 or 0.9 here and it will be placed near its edge. You can also adjust this when painting using the tool settings bar; both options are cummulative.
- `id: int = 0` The user settable ID of the mesh. You can change this to reorder meshes in the list.
- `last_lod: int = 9` Sets the farthest Level of Detail (LOD) that will be rendered. Farther LODs (greater than this number) will be ignored.
- `last_shadow_lod: int = 9` Sets the farthest Level of Detail (LOD) that will cast shadows. Farther LODs (greater than this number) won't cast shadows. If `shadow_impostor` is greater than this number, the shadow impostor will still cast shadows.
- `lod0_range: float = 32.0` Sets `GeometryInstance3D.visibility_range_end` on all MultiMeshInstances used by this mesh at the closest Level of Detail (LOD), the most detailed.
Allows the renderer to cull MMIs beyond this distance. The next LOD level will use this value for its `GeometryInstance3D.visibility_range_begin`.
Set to 0 to disable culling and see this LOD at any distance.
- `lod1_range: float = 64.0` Sets the end visible range for LOD1. See `lod0_range`.
- `lod2_range: float = 96.0` Sets the end visible range for LOD2. See `lod0_range`.
- `lod3_range: float = 128.0` Sets the end visible range for LOD3. See `lod0_range`.
- `lod4_range: float = 160.0` Sets the end visible range for LOD4. See `lod0_range`.
- `lod5_range: float = 192.0` Sets the end visible range for LOD5. See `lod0_range`.
- `lod6_range: float = 224.0` Sets the end visible range for LOD6. See `lod0_range`.
- `lod7_range: float = 256.0` Sets the end visible range for LOD7. See `lod0_range`.
- `lod8_range: float = 288.0` Sets the end visible range for LOD8. See `lod0_range`.
- `lod9_range: float = 320.0` Sets the end visible range for LOD9. See `lod0_range`.
- `lod_count: int = 0` Provides the detected number of Levels of Detail (LODs) found in the provided scene file or generated mesh. Read only.
- `material_overlay: Material` This sets `GeometryInstance3D.material_overlay`, which applies an overriding material using `next_pass` that overlays the base material.
- `material_override: Material` This sets `GeometryInstance3D.material_override`, which replaces the rendered mesh material with this one.
- `name: String = "New Mesh"` The user specified name for this asset.
- `scene_file: PackedScene` Specifies the PackedScene (.tscn, .scn, .glb, .fbx, etc) to load the mesh from. See the top description.
- `shadow_impostor: int = 0` Uses this lower quality Level of Detail (LOD) to calculate shadows (as an impostor) instead of the visible mesh.
e.g. Normally each LOD casts its own shadows. Given LOD0-3, if `shadow_impostor = 2` then when LOD0-1 are visible, they are set to no shadows and LOD2 is set to cast shadows only. When LOD2-3 are visible, each casts their own shadow as normal.
Increase to improve performance by lowering shadow quality.
Shadow impostors are disabled if this is set to 0 or if `cast_shadows` is set to shadows only.
- `visibility_layers: int = 1` Sets `VisualInstance3D.layers`, which defines the rendering layers the MultiMeshInstance3Ds for this mesh asset are drawn on.

### Methods

- `clear() -> void` Resets this resource to default settings.
- `get_highlight_color() -> Color const` Returns the color of the current highlight material, if any.
- `get_instance_count() -> int const` Returns the number of instances on the ground for this mesh asset.
- `get_lod_range(lod: int) -> float const` Returns the far visible distance for the specified Level of Detail (LOD). The near visible distance is the LOD range for the next closest LOD.
- `get_mesh(lod: int = 0) -> Mesh const` Returns the `Mesh` resource for the specified Level of Detail (LOD).
- `get_thumbnail() -> Texture2D const` Returns the thumbnail generated by `Terrain3DAssets`.
- `is_highlighted() -> bool const` Returns true if the instances for this mesh asset are currently highlighted on the ground. For editor use.
- `set_highlighted(enabled: bool) -> void` Enables or disables adding a highlight material with a random color to the overlay slot for all instances of this mesh asset.
- `set_lod_range(lod: int, distance: float) -> void` Sets the far visible distance for the specified Level of Detail (LOD).

### Signals

- `id_changed(type: int, old_id: int, new_id: int)` Emitted when `id` is changed with the AssetType (TYPE_TEXTURE or TYPE_MESH), and old and new IDs.
- `instance_count_changed()` Emitted when instances of this mesh asset have been added or removed.
- `instancer_setting_changed(id: int)` Emitted when instancer specific settings are changed on this mesh asset, such as `cast_shadows`, and triggers an instancer rebuild.
- `setting_changed(id: int)` Emitted when settings are changed, other than those tracked by other signals.

### Constants and enums

- `GenType.TYPE_NONE = 0` No generated mesh is in use, likely because a scene file is used.
- `GenType.TYPE_TEXTURE_CARD = 1` Generates a QuadMesh to be used as a texture card.
- `GenType.TYPE_MAX = 2` Maximum value for this enum.


## Terrain3DRegion (inherits Resource)

This resource stores all map data for Terrain3D. See [Controlmap Format](https://terrain3d.readthedocs.io/en/stable/docs/controlmap_format.html) and [Data Format Changelog](https://terrain3d.readthedocs.io/en/stable/docs/controlmap_format.html).

### Properties

- `color_map: Image` This map stores wetness that modifies texture roughness and color that is multipled into the terrain textures.
`get_color_map()` returns the uncompressed map, only.
In game, this map will be cleared if `Terrain3D.color_compress_mode` is set and `Terrain3D.keep_uncompressed_color` is not.
Image format: FORMAT_RGBA8, 32-bits per pixel as four 8-bit components.
**RGB** is used for color, which is multiplied by albedo in the shader. Multiply is a blend mode that only darkens.
**A** is used for a roughness modifier. A value of 0.5 means no change to the existing texture roughness. Higher than this value increases roughness, lower decreases it.
- `compressed_color_map: Image` This is the compressed version of the `color_map`.
In editor, it will be cleared and will be regenerated upon save if the region is modified or `Terrain3D.color_compress_mode` is set differently than what is stored on disk.
In game, this map will be used by the renderer if available. The compressed color map cannot be read or written to per pixel, so if you want to edit or read it at runtime, disable color compression or use `Terrain3D.keep_uncompressed_color`.
- `control_map: Image` This map tells the shader which textures to use where, how to blend, where to place holes, etc.
Image format: FORMAT_RF, 32-bit per pixel as full-precision floating-point.
However, we interpret these images as format: [RenderingDevice.DATA_FORMAT_R32_UINT](https://docs.godotengine.org/en/stable/classes/class_renderingdevice.html#class-renderingdevice-constant-data-format-r32-uint) aka OpenGL RG32UI 32-bit per pixel as unsigned integer. See [Control map format](https://terrain3d.readthedocs.io/en/stable/docs/controlmap_format.html).
- `deleted: bool = false` This region is marked for deletion. It won't be rendered once `Terrain3DData.update_maps` rebuilds the map index. The file will be deleted from disk on `save`.
- `edited: bool = false` This region is marked for updating by `Terrain3DData.update_maps` and for undo/redo tracking when set between `Terrain3DEditor.start_operation` and `Terrain3DEditor.stop_operation`. The latter method clears the edited flag. This flag serves a different purpose than `modified`.
- `height_map: Image` This map contains the real value heights for the terrain.
Image format: FORMAT_RF, 32-bit per pixel as full-precision floating-point.
Heights sent to the vertex shader on the GPU which modifies the mesh in real-time.
Editing is always done in 32-bit. We do provide an option to save as 16-bit, see `Terrain3D.save_16_bit`.
- `height_range: Vector2 = Vector2(0, 0)` The current minimum and maximum height range for this region, used to calculate the AABB of the terrain. Update it with `update_height`, and recalculate it with `calc_height_range`.
- `instances: Dictionary = {}` A Dictionary that stores the instancer transforms for this region.
The format is instances{mesh_id:int} -> cells{grid_location:Vector2i} -> ( Array:Transform3D, PackedColorArray, modified:bool ). That is:
- A Dictionary keyed by mesh_id that returns:
- A Dictionary keyed by the grid location of the 32 x 32m cell that returns:
- A 3-item Array that contains:
- 0: An Array of Transform3Ds
- 1: A PackedColorArray with instance colors, same index as above
- 2: A bool that tracks if this cell has been modified
After changing this data, call `Terrain3DInstancer.update_mmis` to rebuild the MMIs.
- `location: Vector2i = Vector2i(2147483647, 2147483647)` The location in region grid space `(world space / region_size)` coordinates. e.g. (-1, 1) equates to (-1024, 1024) in world space given a `region_size` of 1024.
- `modified: bool = false` This region has been modified and will be saved to disk upon `save`. This serves a different purpose than the temporary `edited` setting.
- `region_size: int = 0` The current region size for this region, calculated from the dimensions of the first loaded map. It should match `Terrain3D.region_size`.
- `version: float = 0.8` The data format version. This is independent of the Terrain3D version, though they often align.
- `vertex_spacing: float = 1.0` Stored instancer transforms are laterally scaled by this value. This value is manage by the instancer on loading or when `Terrain3D.vertex_spacing` is set, and shouldn't be manually adjusted.

### Methods

- `calc_height_range() -> void` Recalculates the height range for this region by looking at every pixel in the heightmap.
- `clear() -> void` Unreferences the maps and resets all member variables to default values.
- `clear_color_map() -> void` Clears the uncompressed color map. Does not mark the region modified.
- `clear_compressed_color_map() -> void` Clears the compressed color map. Does not mark the region modified.
- `compress_color_map(mode: int) -> void` Compresses the color map with the specified compression mode. Compression only works in the editor, not at runtime.
- `dump(verbose: bool = false) -> void const` Dumps information about the data in the region, including instance IDs, counts, and data pointers.
- `get_active_color_map() -> Image const` Returns the compressed color map if valid, otherwise returns the uncompressed map.
- `get_data() -> Dictionary const` Returns all data in this region in a dictionary.
- `get_map(map_type: int) -> Image const` Returns the specified image map. Returns the compressed color map if requested and valid.
- `get_maps() -> Image[] const` Returns an Array[Image] with height, control, and color maps. Returns the compressed color map if valid.
- `is_color_compressed() -> bool const` Returns true if the compressed color map is valid.
- `sanitize_map(map_type: int, map: Image) -> Image const` Validates and adjusts the map size and format if possible, or creates a usable blank image in the right size and format.
- `sanitize_maps() -> void` Sanitizes all map types. See `sanitize_map`.
- `save(path: String = "", save_16_bit: bool = false, color_compress_mode: int = 5) -> int` Saves this region to the current file name.
- path - specifies a directory and file name to use from now on.
- 16-bit - saves this region with 16-bit height map instead of 32-bit. This process is lossy. Does not change the bit depth in memory.
- color_compress_mode - compresses the color map on save. Only works in the editor.
- `set_data(data: Dictionary) -> void` Overwrites all local variables with values in the dictionary.
- `set_map(map_type: int, map: Image) -> void` Assigns the provided map to the desired map type.
- `set_maps(maps: Image[]) -> void` Expects an array with three images in it, and assigns them to the height, control, and color maps.
- `update_height(height: float) -> void` When sculpting, this is called to provide the current height. It may expand the vertical bounds, which is used to calculate the terrain AABB.
- `update_heights(low_high: Vector2) -> void` When sculpting the terrain, this is called to provide both a low and high height. It may expand the vertical bounds, which is used to calculate the terrain AABB.
- `validate_map_size(map: Image) -> bool const` This validates the map size according to previously loaded maps.

### Constants and enums

- `MapType.TYPE_HEIGHT = 0` Height map - real values, eg. 10m, 44.5m.
- `MapType.TYPE_CONTROL = 1` Control map - defines where textures and holes are placed.
- `MapType.TYPE_COLOR = 2` Color map - paints color and wetness on the terrain.
- `MapType.TYPE_MAX = 3` The number of elements in this enum. Often used to specify all map types for functions that request one.


## Terrain3DTextureAsset (inherits Terrain3DAssetResource)

A set of texture files and settings that gets added to a `Terrain3DAssets` resource. Textures must be prepared according to the [documentation](https://terrain3d.readthedocs.io/en/stable/docs/texture_prep.html).

### Properties

- `albedo_color: Color = Color(1, 1, 1, 1)` This color is multiplied by the albedo texture in the shader.
- `albedo_texture: Texture2D` The texture file with albedo on RGB and height on A.
- `ao_light_affect: float = 0.0` This value is applied directly to the AO_LIGHT_AFFECT in the shader, which dictates how much ambient occlusion affects light from Light3Ds. 0 means AO only affects ambient light. 1 means it also affects lights.
- `ao_strength: float = 0.5` The strength of ambient occlusion, which darkens areas of this texture dictated by the ambient occlusion map. If you have not provided an AO texture, an AO value is approximated by the normal map automatically.
- `detiling_rotation: float = 0.0` The shader rotates UV lookups in a detiling pattern based on this value.
- `detiling_shift: float = 0.0` The shader laterally shifts UV lookups in a detiling pattern based on this value.
- `displacement_offset: float = 0.0` Offset that can be used to raise or lower the displaced surface height for this material.
Example: slightly lowering a cobblestone texture so the tops of the cobbles match collision.
- `displacement_scale: float = 0.0` The scale of the displaced surface height for this material.
- `id: int = 0` The user settable ID of the texture, between 0 and 31. You can change this to reorder textures in the list, however it won't change the ID painted on the terrain.
- `name: String = "New Texture"` A user specified name for this texture set.
- `normal_depth: float = 1.0` Increases or decreases the strength of the normal texture.
- `normal_texture: Texture2D` The texture file with normal on RGB and roughness on A.
- `roughness: float = 0.0` Increases or decreases the roughness texture values.
- `uv_scale: float = 0.1` The scale of the textures.

### Methods

- `clear() -> void` Clears the texture files and settings.
- `get_highlight_color() -> Color const` Returns the color of the current highlight, if any.
- `get_thumbnail() -> Texture2D const` Returns the generated thumbnail.
- `is_highlighted() -> bool const` Returns true if this texture is currently highlighted on the ground. For editor use.
- `set_highlighted(enabled: bool) -> void` Enables or disables adding a random highlight color to this texture wherever placed on the ground.

### Signals

- `file_changed()` Emitted when `albedo_texture` or `normal_texture` are changed.
- `id_changed(type: int, old_id: int, new_id: int)` Emitted when `id` is changed with the AssetType (TYPE_TEXTURE or TYPE_MESH), and old and new IDs.
- `setting_changed()` Emitted when any setting is changed, other than id, albedo_texture, or normal_texture.


## Terrain3DUtil (inherits Object)

This class contains static utility functions. Reference them with the full class name. Eg. `Terrain3DUtil.as_float()`.
Or you can instance the class for a shorter alias:

```gdscript
var util := Terrain3DUtil.new()
var my_float: float = util.as_float(my_int)
```

**Note on uints**: Various functions refer to unsigned integers as uint. Though GDScript doesn't support unsigned integers as a type, the C++ that receives and returns these values will interpret them all as unsigned.
**Note on bitwise-ORing**: To write back to a control map, encode your values and bitwise OR the results, then reinterpret that uint as a float. The shader will interpret the float as uint and extract the bits.

```gdscript
var bits: int = util.enc_base(base_id) | util.enc_overlay(over_id) | \
util.enc_blend(blend) | util.enc_uv_rotation(uvrotation) | \
util.enc_uv_scale(uvscale) | util.enc_auto(autoshader) | \
util.enc_nav(navigation) | util.enc_hole(hole)
var color: Color = Color(util.as_float(bits), 0., 0., 1.)
data.set_control(global_pos, color)
```

### Methods

- `as_float(value: int) -> float static` Returns a float typed variable with the contents of the memory stored in value, an integer typed variable.
This function does not convert integer values to float values (e.g. 4 -> 4.0). It reinterprets the memory block as if it were a float. If the data in value was a valid integer, it is now an invalid float.
`my_float == util.as_float(util.as_uint(my_float))`
See `as_uint` for the opposite.
- `as_uint(value: float) -> int static` Returns an integer typed variable with the contents of the memory stored in value, a float typed variable.
This function does not convert float values to integer values (e.g. 4.0 -> 4). It reinterprets the memory block as if it were an integer. If the data in value was a valid float, it is now a valid integer, but probably an unexepctedly large value.
`my_int == util.as_uint(util.as_float(my_int))`
See `as_float` for the opposite.
- `black_to_alpha(image: Image) -> Image static` Receives an image with a black background and returns one with a transparent background, aka an alpha mask.
- `enc_auto(pixel: bool) -> int static` Returns a control map uint with the auto shader bit set. See the top description for usage.
- `enc_base(base: int) -> int static` Returns a control map uint with the base texture ID encoded. See the top description for usage.
- `enc_blend(blend: int) -> int static` Returns a control map uint with the blend value encoded. See the top description for usage.
- `enc_hole(pixel: bool) -> int static` Returns a control map uint with the hole bit set. See the top description for usage.
- `enc_nav(pixel: bool) -> int static` Returns a control map uint with the nav bit set. See the top description for usage.
- `enc_overlay(overlay: int) -> int static` Returns a control map uint with the overlay texture ID encoded. See the top description for usage.
- `enc_uv_rotation(rotation: int) -> int static` Returns a control map uint with the texture rotation encoded. See the top description for usage.  See `get_uv_rotation` for values.
- `enc_uv_scale(scale: int) -> int static` Returns a control map uint with the texture scale encoded. See the top description for usage. See `get_uv_scale` for values.
- `filename_to_location(filename: String) -> Vector2i static` Converts a file name string like `terrain3d-01_02.res` to a region location like `(-1, 2)`. - is negative, _ is positive.
- `get_base(pixel: int) -> int static` Returns the base texture ID from a control map pixel.
- `get_blend(pixel: int) -> int static` Returns the blend value from a control map pixel.
- `get_compress_mode(image_format: int) -> int static` Converts a Godot `Image.Format` enum value to a `Terrain3D.CompressMode` enum value (equivalent to Godot `Image.CompressMode`).
e.g. Input `Image::FORMAT_DXT5` and receive Godot `Terrain3D.CompressMode.COMPRESS_S3TC`.
- `get_filled_image(size: Vector2i, color: Color, create_mipmaps: bool, format: int) -> Image static` Returns an Image filled with a specified color and format.
If `color.a < 0`, its filled with a checkered pattern multiplied by `color.rgb`.
The behavior changes if a compressed format is requested:
- If the editor is running and the format is DXT1, DXT5, or BPTC_RGBA, it returns a filled image in the requested color and format.
- All other compressed formats return a blank image in that format.
The reason for this is the Image compression library is available only in the editor. And it is unreliable, offering little control over the output format, choosing automatically and often wrong. We have selected a few compressed formats it gets right.
- `get_min_max(image: Image) -> Vector2 static` Returns the minimum and maximum r channel values of an Image. Used for heightmaps.
- `get_overlay(pixel: int) -> int static` Returns the overlay texture ID from a control map pixel.
- `get_thumbnail(image: Image, size: Vector2i = Vector2i(256, 256)) -> Image static` Returns an Image normalized and converted to RGB8. Used for creating a human viewable image of a heightmap, at any size.
- `get_uv_rotation(pixel: int) -> int static` Returns the texture rotation from a control map pixel. Values are 0 - 15, which provides degrees when multiplied by 22.5. (360/16).
- `get_uv_scale(pixel: int) -> int static` Returns the texture scale modification from a control map pixel. Values are an index into the array `{ 0, 20, 40, 60, 80, -60, -40, -20 }`. 0 indicates no scale modification. Index 2 indicates a 40% increase in texture scale at that pixel. Index -1 or 7 indicates a -20% texture scale change.
- `is_auto(pixel: int) -> bool static` Returns true if the control map pixel has the autoshader bit set.
- `is_hole(pixel: int) -> bool static` Returns true if the control map pixel has the hole bit set.
- `is_nav(pixel: int) -> bool static` Returns true if the control map pixel has the nav bit set.
- `load_image(file_name: String, cache_mode: int = 0, r16_height_range: Vector2 = Vector2(0, 255), r16_size: Vector2i = Vector2i(0, 0)) -> Image static` Loads a file from disk and returns an Image.
`filename` - The file name on disk to load. Loads EXR, R16/RAW, PNG, or a ResourceLoader format (jpg, res, tres, etc).
`cache_mode` - Send this flag to the resource loader to force caching or not.
`height_range` - Heights for R16 format. x=Min & y=Max value ranges. Required for R16 import.
`size` - Image dimensions for R16 format. Default (0,0) auto detects size, assuming square images. Required for non-square R16.
- `location_to_filename(region_location: Vector2i) -> String static` Converts a region location like `(-1, 2)` to a file name string like `terrain3d-01_02.res`. - is negative, _ is positive.
- `luminance_to_height(src_rgb: Image) -> Image static` Generates a greyscale RGB8 height texture from the luminance values of the source image.
- `pack_image(src_rgb: Image, src_a: Image, src_ao: Image, invert_green: bool = false, invert_alpha: bool = false, normalize_alpha: bool = false, alpha_channel: int = 0, ao_channel: int = 0) -> Image static` Returns an RGBA Image packed for terrain usage.
- `src_rgb` - The source Image for the RGB channels.
- `src_a` - The source image for the A channel.
- `invert_green` - Inverts the green channel to convert between OpenGL and DirectX normal maps.
- `invert_alpha` - Inverts the alpha channel to convert between Roughness and Smoothness maps.
- `normalize_alpha` - Normalizes the alpha channel to use full range for height map.
- `alpha_channel` - The channel index (0-3: R,G,B,A) to use from src_a for the alpha channel.
- `ao_channel` - The channel index (0-3: R,G,B,A) to use from src_ao for the ambient occlusion channel.

