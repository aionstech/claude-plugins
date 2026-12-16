# Effekseer for C++ (1.80)

The runtime is in https://github.com/effekseer/Effekseer (MIT; the DirectX renderers also carry DirectX Tool Kit's licence and Vulkan carries glslang's, see `LICENSE_RUNTIME_DIRECTX` and `LICENSE_RUNTIME_VULKAN`). The official guide for DirectX 11/12 is `docs/Help_Cpp/18x/Guide_Cpp_En.md` in that repo, and the `Examples/` folder has one program per backend (DirectX9, DirectX11, DirectX12, OpenGL, Vulkan, Metal) plus Distortion, Multithread, Trigger, GpuParticles, NetworkServer, CustomLoader and CustomAsyncLoader.

## Build

Effekseer for C++ ships as source (the EffekseerForCpp zip on the releases page, or the repository) and is built with CMake. Follow the official guide for the exact steps: https://github.com/effekseer/Effekseer/blob/master/docs/Help_Cpp/18x/Guide_Cpp_En.md

- **Windows:** the release includes a build script for Visual Studio. Pick the preset that matches your Visual Studio version and architecture (x86 for Win32), and choose the runtime library to match your project: the DLL runtime for /MD or /MDd, the static one for /MT or /MTd. A mismatch gives link errors. Presets marked *with Vulkan* are only for Vulkan.
- **macOS:** the release includes an Xcode build script (Metal through LLGI).
- **Other:** plain CMake. Useful options: `BUILD_GL` (on), `BUILD_VULKAN` (off), `BUILD_EXAMPLES` (on), `NETWORK_ENABLED` (on). The official scripts set a debug postfix of `d`, which gives `Effekseerd.lib` style debug libraries.

The build output has `include/` and `lib/` folders. Link `Effekseer` + `EffekseerRendererCommon` + the renderer you use (`EffekseerRendererDX11`, `EffekseerRendererDX12`, `EffekseerRendererGL`, …), with the `d` versions in Debug.

## Setup (DirectX 11)

```cpp
#include <Effekseer.h>
#include <EffekseerRendererDX11.h>

// Manager: owns effect instances. The number is the instance limit.
Effekseer::ManagerRef manager = Effekseer::Manager::Create(8000);

// Renderer: wraps your device. The number is the quad limit.
auto graphicsDevice = EffekseerRendererDX11::CreateGraphicsDevice(d3dDevice, d3dContext);
EffekseerRenderer::RendererRef renderer = EffekseerRendererDX11::Renderer::Create(graphicsDevice, 8000);

manager->SetSpriteRenderer(renderer->CreateSpriteRenderer());
manager->SetRibbonRenderer(renderer->CreateRibbonRenderer());
manager->SetRingRenderer(renderer->CreateRingRenderer());
manager->SetTrackRenderer(renderer->CreateTrackRenderer());
manager->SetModelRenderer(renderer->CreateModelRenderer());

manager->SetTextureLoader(renderer->CreateTextureLoader());
manager->SetModelLoader(renderer->CreateModelLoader());
manager->SetMaterialLoader(renderer->CreateMaterialLoader());
manager->SetCurveLoader(Effekseer::MakeRefPtr<Effekseer::CurveLoader>());

// Must match your engine's handedness: RH or LH.
manager->SetCoordinateSystem(Effekseer::CoordinateSystem::RH);

// Load once per effect file; the path is char16_t, so use u"..." literals.
// Optional 3rd argument: magnification (scale) for the whole effect.
Effekseer::EffectRef effect = Effekseer::Effect::Create(manager, u"Laser01.efkefc", 1.0f);
```

Types ending in `Ref` are reference-counted smart pointers; they free themselves. Loading is slow, so create each `EffectRef` once and play it many times.

Other backends differ only in the renderer: OpenGL uses `EffekseerRendererGL::CreateGraphicsDevice(EffekseerRendererGL::OpenGLDeviceType::OpenGL3)` (also `OpenGL2`, `OpenGLES2`, `OpenGLES3`) and `EffekseerRendererGL::Renderer::Create(graphicsDevice, 8000)`. DirectX 12 needs a command queue, the render-target and depth formats, a `SingleFrameMemoryPool` and a `CommandList` (below).

## Every frame

```cpp
// Game logic
Effekseer::Handle handle = manager->Play(effect, 0.0f, 0.0f, 0.0f);   // when needed
manager->AddLocation(handle, Effekseer::Vector3D(0.2f, 0.0f, 0.0f));

// Update (DeltaFrame is in 60 fps frames: deltaSeconds * 60)
Effekseer::Manager::LayerParameter layer;
layer.ViewerPosition = cameraPosition;
manager->SetLayerParameter(0, layer);

Effekseer::Manager::UpdateParameter update;
update.DeltaFrame = deltaSeconds * 60.0f;
manager->Update(update);

// Draw, inside your frame between clear and present
renderer->SetTime(totalSeconds);
renderer->SetProjectionMatrix(projection);   // Effekseer::Matrix44
renderer->SetCameraMatrix(view);
renderer->BeginRendering();
Effekseer::Manager::DrawParameter draw;
draw.ZNear = 0.0f;
draw.ZFar = 1.0f;
draw.ViewProjectionMatrix = renderer->GetCameraProjectionMatrix();
manager->Draw(draw);
renderer->EndRendering();
```

`UpdateParameter` also has `UpdateInterval` (with DeltaFrame 2 and interval 1, effects update twice) and `SyncUpdate` (false updates asynchronously; then call nothing but Draw until it finishes). Matrices are `Effekseer::Matrix44`, with `PerspectiveFovRH`/`LH` (and `_OpenGL` variants for OpenGL's -1..1 depth range), `OrthographicRH`/`LH` and `LookAtRH`/`LH`; copy your engine's camera into them each frame.

**DirectX 12 extras:** at frame start `memoryPool->NewFrame(); EffekseerRendererDX12::BeginCommandList(commandList, d3dCommandList); renderer->SetCommandList(commandList);`. After `EndRendering()`: `renderer->SetCommandList(nullptr); EffekseerRendererDX12::EndCommandList(commandList);`. On shutdown, reset the command list, memory pool and renderer in that order.

## Controlling a handle

`Manager` methods taking a `Handle`: `SetLocation`, `AddLocation`, `SetRotation(handle, x, y, z)` or `(handle, axis, angle)`, `SetScale`, `SetAllColor`, `SetTargetLocation`, `SetDynamicInput(handle, 0–3, value)`, `SendTrigger(handle, 0–3)`, `SetSpeed`, `SetPaused`, `SetShown`, `StopEffect` (instantly), `StopRoot` (stop spawning, let particles finish), `Exists`, `GetInstanceCount`. Also `SetPausedToAllEffects`, `StopAllEffects`.

For looping, check `Exists(handle)` each frame and play again when it is false.

## Live editing

```cpp
auto server = Effekseer::Server::Create();
server->Start(60000);
server->Register(u"Laser01", effect);   // key = file name the editor edits
// each frame:
server->Update(&manager, 1);
```

Then connect from the editor's *Network* window. Built when `NETWORK_ENABLED` is on.

## Custom loading

To read from archives or memory, derive from `Effekseer::FileInterface` (`DefaultFileInterface` reads plain files) and pass it to the loaders, for example `renderer->CreateTextureLoader(fileInterface)` and `CreateModelLoader(fileInterface)`, or write your own loader classes. You can also call `Effekseer::Effect::Create(manager, data, size, magnification)` with bytes you loaded. See `Examples/CustomLoader` and `Examples/CustomAsyncLoader`.

## Common errors

- **Cannot open include or lib file**: include and library directories not set for the active configuration and platform.
- **Unresolved externals or `RuntimeLibrary` mismatch**: rebuild Effekseer with the same /MD vs /MT choice and the same architecture as your project.
- **Effect loads but nothing shows**: coordinate system or camera matrices don't match your engine, `Draw` is outside your render pass, or the effect is tiny (use the magnification argument).
- **`Effect::Create` returns null**: wrong path (relative to the working directory), a non-`u""` string, or an effect saved by a newer editor than the runtime.
