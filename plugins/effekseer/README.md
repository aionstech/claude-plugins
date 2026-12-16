# Effekseer plugin

**Unofficial.** This plugin is not made, reviewed or endorsed by the Effekseer project.

Gives Claude working knowledge of Effekseer (https://github.com/effekseer/Effekseer, version 1.80), the open-source particle effect editor, and its official runtimes for Unity, Godot 4, Unreal Engine and C++.

## Getting it

Add it from Claude's plugin directory. It is also listed in the AIONS plugin marketplace, described on the repository's main page: https://github.com/aionstech/claude-plugins

## What it does

The `effekseer` skill loads when you ask about Effekseer: building effects from nodes, spawning, triggers and dynamic parameters, renderers and materials, exporting and recording, and playing effects in an engine. It covers getting each official plugin running, the components and API calls to play and control effects, URP and HDRP setup in Unity, live editing over the network, and the problems people hit most (version mismatches, effects too small, missing textures).

## Contents

- `skills/effekseer/SKILL.md`: file formats, rules that prevent common problems, playing an effect in each engine
- `skills/effekseer/references/editor.md`: the editor's panels, triggers, dynamic parameters, export, recording, network
- `skills/effekseer/references/unity.md`: EffekseerForUnity 1.80.8
- `skills/effekseer/references/godot.md`: EffekseerForGodot4 1.80.7
- `skills/effekseer/references/unreal.md`: EffekseerForUE 1.80.8
- `skills/effekseer/references/cpp-runtime.md`: Effekseer for C++ 1.80

The text is written by AIONS from Effekseer's documentation and source code. Code examples adapted from Effekseer are © Effekseer Project under the MIT license; both licences are in `LICENSE`.
