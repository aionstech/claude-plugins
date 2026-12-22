# Effekseer plugin

**Unofficial.** This plugin is not made, reviewed or endorsed by the Effekseer project.

Gives Claude working knowledge of Effekseer (https://github.com/effekseer/Effekseer, version 1.80), the open-source particle effect editor, and its official runtimes for Unity, Godot 4, Unreal Engine and C++.

## Install in Claude Code

Add the AIONS marketplace once, then install the Effekseer plugin.

```text
/plugin marketplace add aionstech/claude-plugins
/plugin install aions-effekseer@aions-plugins
```

## Try it in Claude Code

![Particles disappear on Low quality and return after the renderer feature is added.](../../demos/effekseer.gif)

*12-second illustrated walkthrough based on the bundled references. Try the prompt below with the plugin installed.*

**Why do my particles disappear on Low quality?**

> My Effekseer effect plays on High but disappears on Low in Unity 6 URP. Both presets use the same scene. Show me how to find the renderer used by each preset and check whether it draws the effect layer.

Include the render pipeline asset assigned to each quality level and the layer of the effect object.

**Check the answer.** Open the [Unity integration notes](skills/effekseer/references/unity.md). Each active renderer needs the EffekseerURPRenderPassFeature. Check its layer mask before changing the effect or exporting it again.

[Try another Effekseer example on Neural Softwares](https://ns.aions.click/plugins/effekseer/?utm_source=github&utm_medium=referral&utm_campaign=claude_plugins&utm_content=effekseer) · [Explore all three plugins](../../README.md)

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
