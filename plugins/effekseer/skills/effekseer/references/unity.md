# EffekseerForUnity (1.80.8)

Official plugin: https://github.com/effekseer/EffekseerForUnity (MIT). Help: https://effekseer.github.io/Help_Unity/ . Package `org.effekseer.effekseerforunity`, minimum Unity 2019.4. The Effekseer 1.8 series adds URP RenderGraph support for Unity 6, trigger APIs and layer masks for URP/HDRP passes. The C++ core runs as a native plugin. Everything is in the `Effekseer` namespace (`using Effekseer;`).

The help pages are older than the code in places. Names below come from the 1.80.8 source.

## Install

Either:
- **Package Manager** (the README recommends it when building on a Mac): *Add package from git URL*
  ```
  https://github.com/effekseer/EffekseerForUnity_Release.git?path=Assets/Effekseer#1808
  ```
  The `#1808` tag pins 1.80.8; drop it for the latest.
- or import `Effekseer.unitypackage` from https://effekseer.github.io/en/download.html .

Samples: `Example/EfkBasic` and `Example/EfkTimeline` in the package.

The macOS native plugin (`EffekseerUnity.dylib`) is notarized by the maintainers. Only a self-built one needs notarizing.

## Importing effects

- Put the `.efkefc` (or `.efk` / `.efkproj`) with its textures, sounds, models (`.efkmodel`) and materials (`.efkmat`, plus `.efkmatd` caches) in `Assets`, keeping the relative paths. Each effect gets an **EffekseerEffectAsset**.
- *Assets > Effekseer > Import Efk File* (1.8) imports an `.efk` together with the files it depends on.
- If textures or materials show up wrong after importing everything at once, **Reimport** the effect.
- Too small? Change **Scale** on the EffekseerEffectAsset. Emitter scale may not enlarge every effect.
- The help advises not putting `.efk`, `.efkproj` or `.efkefc` files in custom `.unitypackage`s. Ship them in the project or rebuild the assets on import.

## Playing with a component: `EffekseerEmitter`

*Add Component > Effekseer > Effekseer Emitter*. Selecting it shows a preview controller in the Scene view.

Fields: `effectAsset`, `playOnStart`, `isLooping` (replays when it ends), `TimingOfUpdate` (`Update` or `FixedUpdate`), `EmitterScale` (`Local` or `Global` scale), `TimeScale` (`Scale` or `Unscale`, i.e. affected by `Time.timeScale` or not).

```csharp
using Effekseer;
using UnityEngine;

public class Spell : MonoBehaviour
{
    public EffekseerEmitter emitter;

    public void Cast(Vector3 target)
    {
        emitter.Play();                       // or emitter.Play(otherAsset)
        emitter.SetTargetLocation(target);    // for effects that use a target
        emitter.SetDynamicInput(0, 0.5f);     // @In0 in dynamic parameters
    }

    public void Charge() => emitter.SendTrigger(0);
}
```

Other members: `Stop()`, `StopImmediate()`, `StopRoot()` (stop spawning, let particles finish), `SetAllColor(Color)`, `GetDynamicInput(i)`, `SetDynamicInputWithWorldPosition(ref Vector3)` / `...LocalPosition` / `...WorldDistance` / `...LocalDistance`, properties `paused`, `shown`, `speed`, `exists`, `instanceCount`, and `handles` (all handles it started). The emitter's GameObject **layer** is copied to its effects, so camera culling masks apply.

Use an emitter for effects that follow an object (auras, trails, weapons).

## Playing from code: `EffekseerSystem.PlayEffect`

```csharp
EffekseerEffectAsset effect = Resources.Load<EffekseerEffectAsset>("Laser01");
EffekseerHandle handle = EffekseerSystem.PlayEffect(effect, transform.position);
handle.SetRotation(transform.rotation);
```

The handle does **not** follow anything: call `SetLocation`, `SetRotation`, `SetScale` yourself. Good for hits and explosions. `EffekseerHandle` also has `Stop()`, `StopRoot()`, `SetAllColor`, `SetTargetLocation`, `SetDynamicInput`, `GetDynamicInput`, `SendTrigger`, `UpdateHandle(deltaFrame)`, `UpdateHandleToMoveToFrame(frame)`, and properties `layer`, `paused`, `shown`, `speed`, `enabled`, `exists`, `instanceCount`.

`EffekseerSystem` also has `PlayEffect(asset, EffekseerPlayEffectParameters)` (position, axis-angle rotation, scale, visibility, speed, four dynamic inputs set at once), `StopAllEffects()`, `SetPausedToAllEffects(bool)`, `StartNetwork()`, `StopNetwork()`.

## Settings

*Assets > Create > Effekseer > Effekseer Settings*. It is added to *Project Settings > Player > Preload Assets* automatically; if settings seem ignored, check it is there.

| Field | Default | Notes |
|---|---|---|
| `RendererType` | `Native` | `Native` draws through the graphics API, multithreaded, on supported platforms. `Unity` draws with compute shaders and runs wherever they work. An unsupported choice falls back automatically. |
| `effectInstances` | 8192 | Maximum number of effect instances. |
| `maxSquares` | 8192 | Max quads drawn at once. |
| `threadCount` | 2 | |
| `soundInstances` | 16 | |
| `enableDistortion` / `enableDistortionMobile` | true / false | Distortion costs a screen copy. |
| `enableDepth` / `enableDepthMobile` | true / false | Needed for soft particles and depth tests. |
| `distortionBufferScale` | 1.0 | |
| `drawInSceneView` | true | |
| `renderAsPostProcessingStack` | false | Draw as a Post Processing Stack v2 effect. |
| `MaintainGammaColorInLinearSpace` | true | Keeps colours matching the editor in Linear colour space. |
| `isRightEffekseerHandledCoordinateSystem` | false | `true` loads effects the way version 1.3 and earlier did; leave `false` so they match the editor. |
| `enableURPRasterPass` | false | URP RenderGraph raster pass when `RendererType` is `Unity`; unsupported setups fall back to the compatibility pass. |
| `NetworkPort` / `DoStartNetworkAutomatically` | 60000 / false | Live editing from the Effekseer editor. |

On mobile, turning off distortion and depth is the main speed-up.

## Universal Render Pipeline

Without this step nothing is drawn in URP:
1. Find the URP asset in *Project Settings > Graphics* (and *Quality*), and the **Renderer** asset it uses (Universal Renderer, formerly Forward Renderer).
2. On that Renderer asset: *Add Renderer Feature > EffekseerURPRenderPassFeature*. Its `LayerMask` limits which layers it draws.
3. Repeat for every Renderer asset the project's quality levels use.

The URP and HDRP code only compiles when the matching pipeline package is installed (`EFFEKSEER_URP_SUPPORT`, `EFFEKSEER_HDRP_SUPPORT`). Updating from 1.5: delete the old `ScriptExternal` folder.

## High Definition Render Pipeline

1. Add a **Custom Pass Volume** (to the camera or a global volume).
2. In *Custom Passes*, add the Effekseer pass (class `EffekseerRenderPassHDRP`).
3. Set *Injection Point* to **Before Post Process**.

## Post Processing Stack v2

Install Post Processing, set up a Post-process Layer and Volume, turn on `renderAsPostProcessingStack` in Effekseer Settings, then add the Effekseer effect to the volume (usually *BeforeStack*). Sorting is then set in *Custom Effect Sorting*.

## Timeline

`EffekseerPlayableAsset` is a clip with `effectAsset`, `emitterObject` and `targetObject` (exposed references). Put it on a Playable Track. See `Example/EfkTimeline`.

## Live editing

Set `NetworkPort`, turn on `DoStartNetworkAutomatically` or call `EffekseerSystem.StartNetwork()`, run the game, and connect from the editor's *Network* window (`127.0.0.1` on the same PC). Open the port in the firewall for another PC.

## Problems

- **Nothing visible**: URP feature or HDRP custom pass missing; Scale too small; layer hidden by the camera's culling mask; emitter has no `effectAsset` or `playOnStart` is off.
- **Effect fails to load after updating the editor**: the editor is newer than the plugin. Update the plugin to the same series.
- **Wrong textures**: reimport the effect after its textures and materials are imported.
- **Effect speeds up or slows down with `Time.timeScale`**: set the emitter's `TimeScale` to `Unscale` if it should not.
- **Bug reports**: https://github.com/effekseer/EffekseerForUnity/issues
