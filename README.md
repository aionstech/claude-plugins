# AIONS Claude plugins

Claude plugins for game developers, made by [AIONS](https://github.com/aionstech).

| Plugin | What it helps with |
|---|---|
| [jolt-physics](plugins/jolt-physics) | The [Jolt Physics](https://github.com/jrouwe/JoltPhysics) C++ library (5.7): setup, bodies, shapes, collision layers, vehicles, characters, determinism, and using it from Godot or Unity. |
| [terrain3d](plugins/terrain3d) | [Terrain3D](https://github.com/TokisanGames/Terrain3D) (1.1) for Godot 4: regions, sculpting and painting, heightmap import, height queries, collision, foliage and performance. |

Both plugins are **unofficial**. They are not made, reviewed or endorsed by the authors of Jolt Physics or Terrain3D. Each one answers from that project's own documentation, which is bundled with its original MIT licence.

## Install in Claude Code

Add this marketplace once:

```
/plugin marketplace add aionstech/claude-plugins
```

Then install either plugin:

```
/plugin install jolt-physics@aions-plugins
/plugin install terrain3d@aions-plugins
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install jolt-physics --marketplace aionstech/claude-plugins
```

From a terminal, the same commands work as `claude plugin marketplace add aionstech/claude-plugins` and `claude plugin install jolt-physics@aions-plugins`.

## Updating

Run `/plugin marketplace update aions-plugins` to pick up new versions.

## Licence

The plugin text written by AIONS is MIT-licensed (see [LICENSE](LICENSE)). Bundled documentation and examples keep their own MIT licences: `plugins/jolt-physics/LICENSE-JOLT` and `plugins/terrain3d/LICENSE-TERRAIN3D`.
