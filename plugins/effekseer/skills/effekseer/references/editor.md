# The Effekseer editor (1.80)

Written from the official tool reference at https://effekseer.github.io/Help_Tool/en/ToolReference/index.html . Panel names below are the ones in the editor's *Window* menu.

## Requirements and install

- Windows 10 or later with DirectX 11 (if it won't start, install `D3DCompiler_47.dll`), or macOS 10.12 or later.
- Windows: the editor is the whole `Tool/` folder. It writes nothing to the registry; delete the folder to uninstall. macOS: copy `Effekseer.app` from the dmg.
- Engine plugins and the C++ runtime are separate downloads.

## Viewer controls

Right-drag rotates, middle-drag (or Shift + right-drag) pans, the wheel (or Ctrl + right-drag) zooms. Drag in a number field to scrub it. Typed values apply on Enter or when focus leaves the field.

## Node tree

An effect is a tree of nodes. Each node spawns particles; a child node spawns its particles from each of its parent's particles. Right-click to add or delete nodes, drag to reorder, click the eye to hide a node (Shift-click to include children).

## Basic settings (per node)

- **Visibility**: unchecked nodes are not drawn, in the editor or in games. Useful for invisible parent nodes that only carry movement.
- **Spawn Count** (or infinite), **Spawn Enabled** at start.
- **Inherit Position / Rotation / Scale**: *Always* (follows the parent every frame), *Only on create* (copied once at spawn), *Never*. Position also has *Only on create – FollowParent*, where children steer toward the parent.
- **Destroy after time** with **Time to live** (frames), **Destroy with parent**, **Destroy when no more children**.
- **Generation Mode**: *Continuous* (one particle every **Spawn Rate** frames; values under 1 spawn several per frame) or *Trigger* (spawn **Particles per Trigger** each time **Spawn Trigger** is fired).
- **Initial Delay** (frames; negative values spawn at frame 0).
- **Spawn Start Trigger**, **Spawn Stop Trigger**, **Destroy on Trigger**: trigger 0–3, *On Parent Removed* or *On Parent Collision*. With Fade-Out set to *Fadeout after destroyed*, destroyed particles fade out.

Triggers are sent from game code: `SendTrigger(index)` in every engine.

## Movement

- **Position**: Fixed, **PVA** (position, velocity, acceleration with random ranges), **Easing**, **F-Curve**, **NURBS-Curve** (uses a `.efkcurve`), plus **ViewOffset**.
- **Force Field (Local)**: Force, Wind, Vortex, Turbulence, Gravity and Attraction, with falloff shapes Sphere, Tube and Cone.
- **Spawning Method**: Point, Line, Circle, Sphere or Model (spawns on a model's vertices/faces). *Set angle on spawn* orients particles to the spawn shape.
- **Rotation**: Fixed, PVA, Easing, F-Curve, *Rotate in the viewpoint direction*, *Rotate in the direction of movement* (1.8).
- **Scale**: Fixed, PVA, Easing, F-Curve, each also as a single uniform value.
- **Easing** supports a middle point and random groups. **F-Curve** gives keyframed curves per component, with sampling and a timeline mode.

## Rendering

**Basic Render Settings** (shared by all draw types):
- **Material**: Default, Lighting, Distortion (Back), or **File** (a `.efkmat` from the Material Editor). **Emissive Scaling** for HDR glow.
- **Blend**: Opacity, Blend (alpha), Add, Sub, Mul.
- **Filter** (Nearest/Linear), **Wrap** (repeat, clamp, mirror in 1.8).
- **Depth Set** / **Depth Test**, **Fade-In** / **Fade-Out**.
- **UV**: the image region to use, in pixels, fixed or changing over time: Animation (sprite-sheet frames, with start time and frame blending), Scroll, F-Curve. 1.8 adds horizontal flip probability.
- **Inherit color** from the parent.
- **Basic Render Settings (Advanced)**: Alpha Texture, UV Distortion Texture, Alpha Cutoff, Falloff, Soft Particles, Blend Texture (with its own alpha and UV distortion textures).

**Draw types** (*Render* panel):
- **Sprite**: quad. *Configuration*: Billboard (always faces the camera, so rotation is ignored), Rotated Billboard (faces the camera, Z axis kept), Fixed Y-axis, Fixed (uses the particle's rotation), Directional Billboard (1.8, Y+ follows the movement direction).
- **Ribbon**: a strip through the particles of one node, for trails and slashes. UV type Stretch, Tile, Tile by particle.
- **Track**: a trail behind each particle, with front, middle and back sizes and per-section colours.
- **Ring**: rings, donuts and crescents with vertex count and inner/outer colours.
- **Model**: a `.efkmodel` mesh, with culling and overall colour.

**Depth**: Z-Offset, depth sort, drawing priority, suppression of scaling by depth.

**Procedural Model**: generates meshes in the editor (Mesh or Ribbon; sphere, cone, cylinder, spline) with noise and vertex colour, without importing a model.

## Lifetime and limits

- **Kill Rules**: delete particles that enter or leave a Box, Sphere or Plane.
- **Collision** (1.8): bounce, friction and lifetime reduction against the ground plane (with a height, local or world) or external collision shapes provided by the game.
- **Culling**: *None* (always drawn) or *Spherical*, a sphere used to skip drawing the effect when it is off screen.
- **Levels Of Details**: up to 4 levels per effect, each with a minimum distance (*Menu > Levels of Details*); level 0 starts at distance 0. Every node is enabled on all levels by default; untick levels on a node so distant effects draw fewer nodes.

## GPU Particles (1.8, preview)

Turning on GPU Particles makes a node an emitter whose particles are simulated on the GPU, for far larger counts. Supported on DirectX 11 (Shader Model 5), DirectX 12, Vulkan and Metal only; not DirectX 9, OpenGL or WebGL. **Not yet supported in Unity, Unreal or Godot.** Its own parameters cover spawn, emission shape, direction and speed, rotation, scale, forces, and rendering (sprite, model or trail).

## Dynamic parameters

*Window > Dynamic Parameter* lets game code change parameters while an effect plays.

1. Add an expression and write it, then press Compile:
   ```
   @O.x = @In0 * 2.0
   ```
   `@O.x` to `@O.w` are the outputs (for colours, RGBA).
2. Right-click a parameter, choose **Dynamic**, and pick the expression.

Inputs: `@P.x`–`@P.w` (the value before the expression), `@In0`–`@In3` (from the game), `@GTime` (seconds since play), `@PTime` (seconds since the parent particle spawned). Functions include `sin`, `cos`, `rand()`, `rand(x)` and `step(edge, x)`, with `+ - * /` and parentheses.

In games: `SetDynamicInput(index 0–3, value)`.

## Sound

Per node: a `.wav`, volume, pitch, panning type (2D mode with Pan from -1 to 1, or 3D mode with a damping range) and delay. Engines play it through their own audio (Unity uses Unity's audio).

## Export and packages

- **File > Save** writes `.efkefc`, which the engines load directly.
- **File > Export > default format** writes a play-only `.efk`. Resources are not copied; the file name can carry a magnification.
- **Effekseer package** (`.efkpkg`): effects plus every resource they reference, for moving to another project. Import it with *File > Import*.
- Since 1.5 there is no separate game output for engines: they load `.efkefc` and set the magnification at load time.

## Recorder

*Window > Recording* renders the effect to a sprite sheet (*Export as a single image*, frames left-to-right then down, *X Count* per row), numbered images, a GIF, or an uncompressed AVI. Set resolution, start and end frame, frame step, and transparency (none, original image, generate alpha, or generate alpha for Blend + Add). Use this for engines without an Effekseer plugin.

## Network (live editing)

The game opens a port and runs the Effekseer network server (Unity: `NetworkPort`, default 60000, with `DoStartNetworkAutomatically` or `EffekseerSystem.StartNetwork()`; Unreal: same settings on `EffekseerSystemComponent`, Windows only). In the editor, open the same effect file, set Address (`127.0.0.1` for the same PC) and Port in *Network*, connect, and press *Send Data*. Auto-connect and *transmit on load / edit / save* are optional.

Limits: the file name must match the one the game loaded (editing `Laser` updates the game's `Laser` effect), and images, models and sounds that don't exist in the game are not applied. Unreal also ignores blend changes. Open the port in the firewall to edit from another PC.

## Profiler (1.8, preview)

Measures CPU and GPU cost of the effect. Not available in every environment.

## Environment

Viewer background colour or image, ground (which 1.8 can use for collisions), bloom and tonemapping. These affect the preview only.

## Tutorials

Step-by-step tutorials (basic effects, ribbons, models, LOD, triggers, materials): https://effekseer.github.io/Help_Tool/en/ToolTutorial/index.html
