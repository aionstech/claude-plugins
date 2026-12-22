# Terrain3D plugin

**Unofficial.** This plugin is not made, reviewed or endorsed by the authors of Terrain3D.

Gives Claude working knowledge of Terrain3D (https://github.com/TokisanGames/Terrain3D, version 1.1.0, for Godot 4.5 and later).

## Install in Claude Code

Add the AIONS marketplace once, then install the Terrain3D plugin.

```text
/plugin marketplace add aionstech/claude-plugins
/plugin install aions-terrain3d@aions-plugins
```

## Try it in Claude Code

![A heightmap expands from a one-metre range to a 200-metre elevation range.](../../demos/terrain3d.gif)

*12-second illustrated walkthrough based on the bundled references. Try the prompt below with the plugin installed.*

**Why is my imported terrain almost flat?**

> My Terrain3D heightmap ranges from 0 to 1. I want the lowest point at -20 m and the peak at 180 m. Which import_scale and height_offset should I use? Show the calculation for the midpoint too.

For your own terrain, include the image format, actual pixel range and target elevations.

**Check the answer.** The [import guide](skills/terrain3d/references/docs/import_export.md) applies scale before offset. With a scale of 200 and an offset of -20, a midpoint of 0.5 becomes 80 m. If your file already contains elevations in metres, check its range before scaling it again.

[Try another Terrain3D example on Neural Softwares](https://ns.aions.click/plugins/terrain3d/?utm_source=github&utm_medium=referral&utm_campaign=claude_plugins&utm_content=terrain3d) · [Explore all three plugins](../../README.md)

## What it does

The `terrain3d` skill loads when you ask about Terrain3D: enabling it, adding a terrain, sculpting and painting, importing heightmaps, querying heights, collision, foliage, navigation, rendering problems and performance. It answers from Terrain3D's own documentation and a reference of every class, property, method and signal generated from its class docs.

## Contents

- `skills/terrain3d/SKILL.md`: setup, key ideas, collision, cameras, common problems
- `skills/terrain3d/references/api.md`: the full Terrain3D API (12 classes)
- `skills/terrain3d/references/docs/`: Terrain3D's documentation pages

Files copied from Terrain3D are © 2023-2026 Cory Petkovsek, Roope Palmroos and contributors, under the MIT license; both licences are in `LICENSE`.
