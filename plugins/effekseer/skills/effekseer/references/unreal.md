# EffekseerForUE (1.80.8)

Official plugin: https://github.com/effekseer/EffekseerForUE (MIT), shown in Unreal as **Effekseer Plugin** (category Rendering). Help: https://effekseer.github.io/Help_UE4/ . Works with Unreal Engine 4.27 and later, including UE5. It ships as source, so the project needs a C++ compiler (Visual Studio 2019 or 2022 on Windows).

## Install

1. Copy the plugin's `Plugins` folder next to your `.uproject`.
2. Add any C++ class to the project (it can stay empty) so the project compiles code.
3. Enable **Effekseer Plugin**, restart, and let the editor compile the project.

The sample project `EffekseerForUE.uproject` has example levels. Upgrading from 1.4: reimport model files.

## Pieces

| Piece | Role |
|---|---|
| `EffekseerSystemComponent` (in `BP_EffekseerSystem`) | Draws all effects. Exactly one per level, and `BP_EffekseerSystem` must sit at (0, 0, 0). |
| `EffekseerEmitterComponent` (in `BP_EffekseerEmitter`) | Plays one effect where it is placed. Can be added to any actor. |
| `EffekseerEffect` asset | Imported `.efkefc`. |
| `EffekseerModel`, `EffekseerMaterial` assets | Imported models and `.efkmat` materials. |

The blueprints are in the plugin's content: turn on *Show Plugin Content* in the Content Browser. Prefer adding `EffekseerEmitterComponent` to your own actors rather than placing extra system components.

## Importing

1. Import **textures, then materials, then effects**. Out of order, resources are not assigned and the effect looks wrong.
2. If an effect has no texture or material: right-click the EffekseerEffect asset > **AssignResources**. If a material has no texture: reimport the EffekseerMaterial, then AssignResources on the effect.
3. Effects are often small: double-click the EffekseerEffect asset and raise its scale.

## Playing

**Placed emitter:** set `Effect` on the EffekseerEmitter component and turn on **Auto Activate**, or call `Activate()` / `Deactivate()`. Other properties: `IsLooping`, `AllColor`, `Speed`, `DynamicInput` (array, indexes 0–3), `bAutoDestroy`, `System` (which system actor draws it). Blueprint functions: `Stop`, `StopRoot`, `Exists`, `SendTrigger(index)`, and `Preview` (runs in the editor).

**From the system component (Blueprint or C++):**

```cpp
#include "EffekseerSystemComponent.h"

FEffekseerHandle Handle = System->Play(HitEffect, HitLocation);
System->SetEffectRotation(Handle, FQuat(HitNormal.Rotation()));
System->SetEffectScaling(Handle, FVector(2.0f));
System->SetEffectDynamicInput(Handle, 0, 0.5f);
System->SendTrigger(Handle, 0);
if (System->Exists(Handle)) { System->StopRoot(Handle); }
```

Also `SetEffectPosition`, `SetEffectSpeed`, `SetEffectAllColor`, `Stop`. A played handle does not follow anything; move it yourself.

**From animations:** add the **Play Effekseer Effect** anim notify (`UAnimNotify_PlayEffekseerEffect`) to an Animation Sequence. Fields: *Effekseer Effect*, `LocationOffset`, `RotationOffset`, `Attached`, `SocketName`.

## System settings

On `EffekseerSystemComponent`: `MaxSprite` (10000), `ColorSpace` (Gamma by default), `ThreadCount` (2), the base materials used for each blend mode (opaque, translucent, additive, subtractive, modulate, lighting, distortion, …), and network settings.

## Live editing (Windows only)

Set `NetworkPort` (default 60000) and turn on `DoStartNetworkAutomatically`, or call `StartNetwork()`. Connect from the editor's *Network* window. Blend-mode changes and images the game hasn't loaded are not applied.

## Known differences from the editor

- Subtractive blending and distortion look different.
- Normal maps on models are not applied.
- Many models in one effect get slow.
- The editor's culling settings are not supported, and materials have no depth-ignore option.
- Greyscale images with alpha display incorrectly; save them as RGBA.

Bug reports: https://github.com/effekseer/EffekseerForUE/issues
