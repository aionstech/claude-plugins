# Jolt Physics plugin

**Unofficial.** This plugin is not made, reviewed or endorsed by the authors of Jolt Physics.

Gives Claude working knowledge of the Jolt Physics library (https://github.com/jrouwe/JoltPhysics, version 5.7.0, December 2026).

## Getting it

Add it from Claude's plugin directory. It is also listed in the AIONS plugin marketplace, described on the repository's main page: https://github.com/aionstech/claude-plugins

## What it does

The `jolt-physics` skill loads when you ask about Jolt: setting it up, creating bodies and shapes, collision layers, wheeled vehicles, characters, determinism, building it, or using it from Godot or Unity. It answers from Jolt's own design document, setup example, vehicle sample and an index of every public header, rather than from memory.

## Contents

- `skills/jolt-physics/SKILL.md`: setup order, common pitfalls, vehicles, characters, engine integration
- `skills/jolt-physics/references/architecture.md`: Jolt's `Docs/Architecture.md`
- `skills/jolt-physics/references/api-changes.md`: breaking API changes by version
- `skills/jolt-physics/references/api-index.md`: every public header and the types it declares
- `skills/jolt-physics/examples/`: HelloWorld and the wheeled vehicle sample, as Markdown

Files copied from Jolt are © 2021 Jorrit Rouwe under the MIT license; both licences are in `LICENSE`.
