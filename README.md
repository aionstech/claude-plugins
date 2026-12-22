# AIONS Claude plugins for game developers

Watch a 12-second illustrated walkthrough, then try the matching prompt in Claude Code. Each example links to the bundled documentation or source so you can check the answer against your project.

| | Plugin | Try a debugging prompt | Demo |
|---|---|---|---|
| <img src="plugins/jolt-physics/.claude-plugin/icon.png" width="36" height="36" alt=""> | [**Jolt Physics**](plugins/jolt-physics)<br>C++ · Jolt 5.7 | [Why does my box fall through the floor?](plugins/jolt-physics/README.md#try-it-in-claude-code) | [Watch GIF](demos/jolt-physics.gif) |
| <img src="plugins/terrain3d/.claude-plugin/icon.png" width="36" height="36" alt=""> | [**Terrain3D**](plugins/terrain3d)<br>Godot 4.5+ · Terrain3D 1.1 | [Why is my imported terrain almost flat?](plugins/terrain3d/README.md#try-it-in-claude-code) | [Watch GIF](demos/terrain3d.gif) |
| <img src="plugins/effekseer/.claude-plugin/icon.png" width="36" height="36" alt=""> | [**Effekseer**](plugins/effekseer)<br>Unity 6 · Effekseer 1.80 | [Why do my particles disappear on Low quality?](plugins/effekseer/README.md#try-it-in-claude-code) | [Watch GIF](demos/effekseer.gif) |

All three plugins are **unofficial**. They are not made, reviewed or endorsed by the authors of Jolt Physics, Terrain3D or Effekseer. Each one answers from that project's own documentation and source; anything copied or adapted keeps its original MIT licence.

## Install in Claude Code

Add this marketplace once:

```
/plugin marketplace add aionstech/claude-plugins
```

Run the command for the plugin you want.

```
/plugin install aions-jolt-physics@aions-plugins
```

```text
/plugin install aions-terrain3d@aions-plugins
```

```text
/plugin install aions-effekseer@aions-plugins
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install aions-jolt-physics --marketplace aionstech/claude-plugins
```

From a terminal, the same commands work as `claude plugin marketplace add aionstech/claude-plugins` and `claude plugin install aions-jolt-physics@aions-plugins`.

## Supported libraries

| Plugin | What it helps with |
|---|---|
| [aions-jolt-physics](plugins/jolt-physics) | The [Jolt Physics](https://github.com/jrouwe/JoltPhysics) C++ library (5.7): setup, bodies, shapes, collision layers, vehicles, characters, determinism, and using it from Godot or Unity. |
| [aions-terrain3d](plugins/terrain3d) | [Terrain3D](https://github.com/TokisanGames/Terrain3D) (1.1) for Godot 4: regions, sculpting and painting, heightmap import, height queries, collision, foliage and performance. |
| [aions-effekseer](plugins/effekseer) | [Effekseer](https://github.com/effekseer/Effekseer) (1.80), the particle effect editor: nodes, triggers, dynamic parameters, export, and playing effects in Unity, Godot 4, Unreal Engine and C++. |

## Updating

Run `/plugin marketplace update aions-plugins` to pick up new versions.

## Licence

The plugin text written by AIONS is MIT-licensed (see [LICENSE](LICENSE)). Bundled documentation and examples keep their own MIT licences, included in each plugin's `LICENSE` file.
