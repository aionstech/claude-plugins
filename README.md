# AIONS Claude plugins

Claude plugins for game developers, made by [AIONS](https://github.com/aionstech).

| Plugin | What it helps with |
|---|---|
| [aions-jolt-physics](plugins/jolt-physics) | The [Jolt Physics](https://github.com/jrouwe/JoltPhysics) C++ library (5.7): setup, bodies, shapes, collision layers, vehicles, characters, determinism, and using it from Godot or Unity. |
| [aions-terrain3d](plugins/terrain3d) | [Terrain3D](https://github.com/TokisanGames/Terrain3D) (1.1) for Godot 4: regions, sculpting and painting, heightmap import, height queries, collision, foliage and performance. |
| [aions-effekseer](plugins/effekseer) | [Effekseer](https://github.com/effekseer/Effekseer) (1.80), the particle effect editor: nodes, triggers, dynamic parameters, export, and playing effects in Unity, Godot 4, Unreal Engine and C++. |

All three plugins are **unofficial**. They are not made, reviewed or endorsed by the authors of Jolt Physics, Terrain3D or Effekseer. Each one answers from that project's own documentation and source; anything copied or adapted keeps its original MIT licence.

## Install in Claude Code

Add this marketplace once:

```
/plugin marketplace add aionstech/claude-plugins
```

Then install any of them:

```
/plugin install aions-jolt-physics@aions-plugins
/plugin install aions-terrain3d@aions-plugins
/plugin install aions-effekseer@aions-plugins
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install aions-jolt-physics --marketplace aionstech/claude-plugins
```

From a terminal, the same commands work as `claude plugin marketplace add aionstech/claude-plugins` and `claude plugin install aions-jolt-physics@aions-plugins`.

## Updating

Run `/plugin marketplace update aions-plugins` to pick up new versions.

## Licence

The plugin text written by AIONS is MIT-licensed (see [LICENSE](LICENSE)). Bundled documentation and examples keep their own MIT licences, included in each plugin's `LICENSE` file.
