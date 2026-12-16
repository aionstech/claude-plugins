# EffekseerForGodot4 (1.80.7)

Official plugin: https://github.com/effekseer/EffekseerForGodot4 (MIT). Help: https://effekseer.github.io/Help_Godot/v4/ . It is a GDExtension (`addons/effekseer/effekseer.gdextension`, `compatibility_minimum = 4.2`), so it needs **Godot 4.2 or later**. For Godot 3 use https://github.com/effekseer/EffekseerForGodot3 .

Prebuilt for Windows (x86_32, x86_64, arm64), macOS (x86_64, arm64), Linux (x86_32, x86_64), Android (armv7, arm64, x86_32, x86_64), iOS (arm64 and simulator) and Web (wasm32, with and without threads). Other targets need a source build (`python3 Dev/Cpp/build.py platform=...` with SCons).

## Install

1. Download the latest release zip from https://github.com/effekseer/EffekseerForGodot4/releases .
2. Copy its `addons` folder into the project, giving `res://addons/effekseer/`.
3. *Project Settings > Plugins*: enable **Effekseer for Godot4**.

## Importing effects

- Copy the `.efkefc` with its textures, sounds, models and materials into `res://`, keeping relative paths. The `.efkefc` imports as an `EffekseerEffect` resource and links its subresources. If they are not linked, Reimport.
- Too small? Select the `.efkefc`, change **scale** in the *Import* dock, press **Reimport**. Node scale may not enlarge every effect.
- Selecting an imported effect previews it in the Inspector. *Open in Effekseer* opens it in the editor once the editor's path is set in *Editor Settings* (`effekseer/editor_path`).

## Nodes

### `EffekseerEmitter3D` (extends `Node3D`)

Plays its `effect` at its transform; position, rotation and scale are applied.

Properties: `effect` (EffekseerEffect), `autoplay` (plays on ready), `autofree` (calls `queue_free()` when finished), `paused`, `speed` (0.0–10.0), `color` (multiplied with the effect), `target_position` (Vector3), `base_render_priority` (int).
Methods: `play()`, `stop()`, `stop_root()`, `is_playing()`, `set_dynamic_input(index, value)` (0–3), `send_trigger(index)` (0–3).
Signal: `finished`.

### `EffekseerEmitter2D` (extends `Node2D`)

Same properties and methods, with `target_position` as a Vector2, plus:
- `orientation` (Vector3, degrees): the effect's 3D rotation, applied before the 2D transform. Adjust it if the effect faces the wrong way.
- `flip_h`, `flip_v`.

2D coordinates are pixels, so give the node a large scale in its `Transform2D`. Known 2D limits: Depth Set, Depth Test and soft particles do nothing, and the material nodes VertexNormal, PixelNormal, VertexTangent and PixelTangent do not work.

```gdscript
extends Node3D

@export var hit_effect: EffekseerEffect
@onready var aura: EffekseerEmitter3D = $Aura

func _ready() -> void:
    aura.finished.connect(func(): print("aura done"))

func on_hit(where: Vector3) -> void:
    # One-shot: spawns an emitter that frees itself when the effect ends.
    EffekseerSystem.spawn_effect_3d(hit_effect, get_tree().current_scene, Transform3D(Basis(), where))

func power_up() -> void:
    aura.set_dynamic_input(0, 1.0)
    aura.send_trigger(0)
```

## `EffekseerSystem` (singleton)

`spawn_effect_2d(effect, parent, xform: Transform2D)` and `spawn_effect_3d(effect, parent, xform: Transform3D)` create an emitter under `parent`, play it and delete it when done; both return the emitter. Also `stop_all_effects()`, `set_paused_to_all_effects(paused)`, `get_total_instance_count()`, `get_total_draw_call_count()`, `get_total_draw_vertex_count()`.

## Project settings

Added by the plugin under `effekseer/` in *Project Settings*: `instance_max_count` (4000), `square_max_count` (16000), `draw_max_count` (256), `sound_script` (`EffekseerSound.gd`, replaceable with your own `.gd` or `.cs`), `color_space` (Gamma by default, or Linear).

## C#

The classes come from a GDExtension, so C# has no typed wrappers. Use the generic API: `emitter.Call("play")`, `emitter.Set("effect", effect)`, `Engine.GetSingleton("EffekseerSystem").Call("spawn_effect_3d", effect, parent, xform)`.

## Problems

- **Effect fails to load after updating the editor**: the editor is newer than the plugin; update the plugin.
- **Textures missing**: Reimport the `.efkefc` after its resources are in the project.
- **Nothing shows in 2D**: scale too small for pixel units, or `orientation` facing away.
- Bug reports: https://github.com/effekseer/EffekseerForGodot4/issues
