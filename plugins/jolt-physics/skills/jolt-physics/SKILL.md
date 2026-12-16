---
name: jolt-physics
description: >
  This skill should be used when the user works with the Jolt Physics C++ library
  (jrouwe/JoltPhysics): "set up Jolt", "add Jolt to my engine", "create a rigid body in Jolt",
  "Jolt vehicle", "WheeledVehicleController", "CharacterVirtual", "collision layers in Jolt",
  "Jolt is not colliding", "Jolt crashes on startup", "build Jolt as a DLL", "Jolt in Godot",
  "Jolt determinism", or asks how a Jolt class, shape, constraint or the simulation step works.
metadata:
  version: "0.1.5"
  jolt-version: "5.7.0 (master, 2026-12-14)"
---

# Jolt Physics

Jolt is a multi-core rigid body, soft body and collision library in C++17 (MIT license). The library lives in `Jolt/`; `HelloWorld/` is the minimal example, `Samples/Tests/` holds a demo for nearly every feature, and `Docs/Architecture.md` is the authoritative design document.

These notes match Jolt 5.7.0. For a newer version, check `references/api-changes.md` and the user's own copy of the source before trusting a signature.

## How to answer

1. Find the type in `references/api-index.md`, then read that header in the user's Jolt source when available. Header comments are Jolt's reference docs.
2. For behavior (layers, sleeping, CCD, determinism, threading rules), read the matching section of `references/architecture.md` rather than answering from memory.
3. For setup code, start from `examples/hello-world.md`. For cars, start from `examples/vehicle-constraint.md`.
4. For build questions (CMake options, platforms, shared library, double precision), point to `Build/README.md` in the Jolt repository (https://github.com/jrouwe/JoltPhysics/blob/master/Build/README.md) and the user's own checkout of it.
5. Point to the Samples demo that shows the feature (for example `Samples/Tests/Vehicle/VehicleConstraintTest.cpp`) so the user can run it.

## Required setup order

Every program follows this order. Most "crashes on first call" reports are a missed step here.

1. `RegisterDefaultAllocator();` (or a custom allocator), then set `Trace` and, under `JPH_ENABLE_ASSERTS`, `AssertFailed`.
2. `Factory::sInstance = new Factory();` then `RegisterTypes();`
3. Create a `TempAllocatorImpl` (HelloWorld uses 10 MB) and a job system (`JobSystemThreadPool(cMaxPhysicsJobs, cMaxPhysicsBarriers, thread::hardware_concurrency() - 1)` or an adapter over the engine's own scheduler).
4. Define layers: an `ObjectLayer` enum, a `BroadPhaseLayerInterface`, an `ObjectVsBroadPhaseLayerFilter` and an `ObjectLayerPairFilter`. All three objects must outlive the `PhysicsSystem`.
5. `PhysicsSystem::Init(maxBodies, numBodyMutexes, maxBodyPairs, maxContactConstraints, bpLayerInterface, objVsBpFilter, objPairFilter);`
6. Create bodies through `GetBodyInterface()`: `CreateAndAddBody(settings, EActivation::Activate)`, or `CreateBody` then `AddBody`.
7. Call `OptimizeBroadPhase()` once after a bulk add, not every frame.
8. Step with `Update(deltaTime, collisionSteps, &tempAllocator, &jobSystem)`. Use 1 collision step per 1/60 s; add one step per extra 1/60 s of delta time.
9. Shut down in reverse: `RemoveBody`, `DestroyBody`, then `UnregisterTypes();`, `delete Factory::sInstance; Factory::sInstance = nullptr;`

## Rules that cause most bugs

- **Defines must match.** Code that includes Jolt headers must use the same `JPH_*` defines the library was built with (`JPH_DOUBLE_PRECISION`, `JPH_CROSS_PLATFORM_DETERMINISTIC`, `JPH_OBJECT_STREAM`, asserts, profile, debug renderer, `JPH_SHARED_LIBRARY`). A mismatch shows up as a startup crash or corrupt memory. `RegisterTypes()` checks some of this in debug builds.
- **Include `<Jolt/Jolt.h>` first**, before any other Jolt header.
- **Units are SI**: metres, kilograms, seconds, radians. Y is up by default, and gravity is `(0, -9.81, 0)`. Keep moving objects roughly between 0.1 m and 10 m.
- **Locking:** `GetBodyInterface()` takes locks and is safe from any thread. `GetBodyInterfaceNoLock()` is faster but only safe when no other thread touches bodies. Never call the locking interface from inside a contact or step callback for a body that is already locked.
- **Never change bodies during `Update()`** except through the documented callbacks. Contact listener callbacks run on worker threads and must be thread-safe.
- **Shapes are reference counted** (`Ref<Shape>` / `RefConst<Shape>`). `ShapeSettings::Create()` returns a `ShapeResult`; check `HasError()` before calling `Get()`.
- **Mesh shapes are for static geometry.** A kinematic or dynamic mesh must never touch another mesh or height field (that collision is ignored, with an assert in debug builds), and a dynamic mesh needs its mass and inertia supplied (`EOverrideMassProperties::MassAndInertiaProvided`). For moving objects use convex shapes, `ConvexHullShape`, or compounds of them. `Shape::MustBeStatic()` reports this.
- **Static bodies never move.** For moved platforms use `EMotionType::Kinematic` and `MoveKinematic`.
- **Sleeping:** a body with no velocity goes to sleep. Setting a position or velocity through `BodyInterface` with `EActivation::Activate` wakes it. `BodyInterface::AddForce` with `EActivation::DontActivate` is dropped on a sleeping body; use `EActivation::Activate` instead.
- **Fast small objects tunnel** unless they use `EMotionQuality::LinearCast` (continuous collision detection).

## Vehicles

Wheeled vehicles are a `VehicleConstraint` on a rigid body, driven by a controller:

- `VehicleConstraintSettings` holds wheels (`WheelSettingsWV` for wheeled cars) plus anti-roll bars, and a `WheeledVehicleControllerSettings` holds the engine, transmission and differentials.
- Create it with `new VehicleConstraint(carBody, settings)`, then add it to the system with `AddConstraint` and as a step listener with `AddStepListener`.
- Set a collision tester: `VehicleCollisionTesterRay` (cheapest), `VehicleCollisionTesterCastSphere` or `VehicleCollisionTesterCastCylinder` (smoothest over kerbs and edges).
- Drive each frame with `static_cast<WheeledVehicleController *>(constraint->GetController())->SetDriverInput(forward, right, brake, handBrake)`, and wake the body when input is non-zero.
- Read the tuning values (suspension frequency and damping, tire friction curves, engine torque curve, gear ratios, anti-roll bars) from `examples/vehicle-constraint.md` before inventing numbers.
- Motorcycles use `MotorcycleController`; tanks use `TrackedVehicleController`.

## Characters

- `CharacterVirtual` is not a rigid body. It is moved by `ExtendedUpdate()` / `Update()` each frame and is the usual choice for players (stairs, slopes, moving platforms).
- `Character` is a rigid body that the simulation pushes around. Use it when other bodies must collide with the character directly, or give a `CharacterVirtual` an inner body (`mInnerBodyShape`).

## Engine integrations

- **Godot 4.4 and later** ship Jolt as a built-in 3D engine: Project Settings > Physics > 3D > Physics Engine = `Jolt Physics`, stored in `project.godot` as `3d/physics_engine="Jolt Physics"` under `[physics]`. No addon is needed; the old `godot-jolt` GDExtension is for Godot 4.3 and earlier. The editor must restart after the change.
- **Unity** needs a native plugin: Jolt built as a shared library with a plain C API (C++ classes cannot cross P/Invoke), called from C# with `[DllImport]`. Keep the handles as `IntPtr` and step Jolt from `FixedUpdate`.
- **Other engines** such as Unreal or custom engines link Jolt as a static library through CMake (`add_subdirectory(Build)` or `FetchContent`) and copy transforms between engine objects and `BodyID`s after each `Update()`.

## Determinism

Jolt is deterministic on one platform and build when the same inputs are applied in the same order. For cross-platform determinism, build with `CROSS_PLATFORM_DETERMINISTIC=ON`. Read the "Deterministic Simulation" and "Rolling Back a Simulation" sections of `references/architecture.md` before advising on networked physics.

## Debugging

- Build `Debug` for asserts, or `Release` for the profiler and debug renderer; `Distribution` strips both.
- `DebugRendererRecorder` records a session that `JoltViewer` plays back.
- When bodies don't collide, check in this order: the layer pair filters return true, the body was added (`BodyInterface::IsAdded`), it is awake, the shape's scale isn't zero, and a moving mesh isn't touching another mesh.
