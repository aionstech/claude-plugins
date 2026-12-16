---
name: effekseer
description: >
  This skill should be used when the user works with Effekseer, the open-source particle effect editor
  and runtime (effekseer/Effekseer): "make a particle effect in Effekseer", "export an Effekseer effect",
  ".efkefc / .efk / .efkpkg file", "play an Effekseer effect in Unity", "EffekseerEmitter",
  "EffekseerSystem.PlayEffect", "Effekseer not showing in URP or HDRP", "Effekseer in Godot",
  "EffekseerEmitter3D", "Effekseer in Unreal", "EffekseerEmitterComponent", "Effekseer C++ runtime",
  "Effekseer with DirectX, OpenGL or Vulkan", "Effekseer dynamic parameters or triggers",
  "Effekseer effect is too small, invisible or missing textures", or asks how an Effekseer node,
  parameter or renderer works.
metadata:
  version: "0.1.3"
  effekseer-version: "1.80.8 (Effekseer 1.8 series)"
---

# Effekseer

Effekseer is a free, MIT-licensed particle effect editor for Windows and macOS, plus runtimes that play its effects in games: a C++ runtime (DirectX 9/11/12, OpenGL, Vulkan, Metal, WebGL) and official integrations for Unity, Unreal Engine, Godot, Cocos2d-x and DX Library. Effects are trees of **nodes**; each node spawns particles, and children inherit position, rotation and scale from their parent particle.

These notes match Effekseer **1.80.8** (released 31 October 2026). Official help: https://effekseer.github.io/Help_Tool/en/ (editor), https://effekseer.github.io/Help_Unity/ , https://effekseer.github.io/Help_Godot/v4/ . Downloads: https://effekseer.github.io/en/download.html and https://github.com/effekseer/Effekseer/releases .

## How to answer

1. Find out which side the question is on: authoring in the editor, or playing in an engine. Then read the matching reference:
   - `references/editor.md`: nodes, spawning, triggers, dynamic parameters, renderers, collisions, GPU particles, export, recording, network editing.
   - `references/unity.md`: EffekseerForUnity install, `EffekseerEmitter`, `EffekseerSystem.PlayEffect`, settings, URP, HDRP, Timeline, network.
   - `references/godot.md`: EffekseerForGodot4 install, `EffekseerEmitter3D` / `EffekseerEmitter2D`, `EffekseerSystem`.
   - `references/unreal.md`: EffekseerForUE install, `EffekseerSystemComponent`, `EffekseerEmitterComponent`, import order.
   - `references/cpp-runtime.md`: building Effekseer for C++, Manager and Renderer setup, the per-frame loop, coordinate systems, handles.
2. Use the class and method names from the references. The official help pages are partly older than the code, and names have changed (for example the URP feature class is `EffekseerURPRenderPassFeature`, not `EffekseerRenderPassFeature`).
3. Effekseer counts time in **frames at 60 fps** (Time to live, Initial Delay, Spawn Rate, F-curve keys). Convert seconds to frames when the user thinks in seconds.

## Files

| Extension | What it is |
|---|---|
| `.efkefc` | The effect as saved by the editor. Editable, and also what the runtimes and engine plugins load. |
| `.efk` | Play-only binary from File > Export (default format). No editor data. Textures, models and sounds are not included: copy them separately, keeping the same relative paths. The export can set a magnification. |
| `.efkpkg` | Effekseer package: one or more `.efkefc` files with their resources, for moving effects between projects. |
| `.efkproj` | Editor format up to 1.4 (with `.efk` for games). Current editors still read it; resave as `.efkefc`. |
| `.efkmat` | Material made in the Material Editor (node-based shader). |
| `.efkmodel` | Model, converted by the editor from FBX, MQO, glTF/GLB, OBJ, geo or bgeo. |
| `.efkcurve` | Curve converted from FBX, used by NURBS-curve movement. |
| Textures and sounds | Ordinary image files and WAV sounds, referenced by relative path. |

Textures and effects shipped with Effekseer's samples are CC0.

## Rules that prevent most problems

- **Editor version must not be newer than the runtime.** The runtime refuses an effect whose binary version is newer than it supports, so an effect saved in editor 1.8 will not play in a 1.7 plugin. Upgrade the engine plugin, or keep the editor on the same series.
- **Effect too small or invisible:** scale the effect asset, not the emitter. Unity: `Scale` on the EffekseerEffectAsset. Godot: `scale` in the Import tab, then Reimport. Unreal: double-click the EffekseerEffect asset and set its scale. C++: the magnification at export or load. Emitter scale may not enlarge every effect, depending on its inheritance settings.
- **Textures or materials missing after import:** import textures, then materials, then effects. Then reimport the effect (Unity, Godot) or run *AssignResources* on it (Unreal).
- **Nothing drawn in Unity URP or HDRP:** the renderer pass is not added. See `references/unity.md`.
- **Rotation ignored on a sprite:** the sprite uses *Billboard*, which always faces the camera. Choose another configuration.
- **A value typed in the editor does not apply:** press Enter or move focus out of the field.
- Each effect accepts **4 dynamic inputs** (index 0 to 3, read as `@In0`–`@In3` in dynamic parameter expressions) and **4 triggers** (0 to 3). Every engine exposes `SetDynamicInput` / `set_dynamic_input` and `SendTrigger` / `send_trigger` with these indexes.

## Playing an effect, by engine

| Engine | Place in scene | Play from code |
|---|---|---|
| Unity | `EffekseerEmitter` component, `Effect Asset`, `Play On Start` | `EffekseerSystem.PlayEffect(asset, position)` returns `EffekseerHandle` |
| Godot 4 | `EffekseerEmitter3D` or `EffekseerEmitter2D` node, `effect`, `autoplay` | `EffekseerSystem.spawn_effect_3d(effect, parent, xform)` |
| Unreal | `BP_EffekseerSystem` at the origin plus `BP_EffekseerEmitter` (or `EffekseerEmitterComponent`), Auto Activate | `EffekseerSystemComponent::Play(effect, position)` returns `FEffekseerHandle` |
| C++ | none | `manager->Play(effect, x, y, z)` returns `Effekseer::Handle` |

A handle from a one-shot `Play` does not follow anything. Move it each frame yourself, or use an emitter attached to the object.

## Editing a running game

The editor can connect to a running game and push edits live (Unity, Unreal on Windows, C++ with a network server). The game opens a port (default 60000 in Unity) and the editor connects from *Network*. Open the port in the firewall to edit from another machine. Details in `references/editor.md`.

## When something else is asked

- Making effects look a certain way (fire, slash, magic circle): build from nodes as `references/editor.md` describes, and point to the official tutorials at https://effekseer.github.io/Help_Tool/en/ToolTutorial/index.html .
- Exporting for engines without a plugin: record the effect as a sprite sheet, image sequence, GIF or AVI (`references/editor.md`, Recording).
- Bugs in Effekseer itself: https://github.com/effekseer/Effekseer/issues . This plugin is unofficial and not affiliated with the Effekseer project.
