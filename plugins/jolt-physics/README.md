# Jolt Physics plugin

**Unofficial.** This plugin is not made, reviewed or endorsed by the authors of Jolt Physics.

Gives Claude working knowledge of the Jolt Physics library (https://github.com/jrouwe/JoltPhysics, version 5.7.0, December 2026).

## Install in Claude Code

Add the AIONS marketplace once, then install the Jolt Physics plugin.

```text
/plugin marketplace add aionstech/claude-plugins
/plugin install aions-jolt-physics@aions-plugins
```

## Try it in Claude Code

![A box falls through the floor until both collision filters allow contact.](../../demos/jolt-physics.gif)

*12-second illustrated walkthrough based on the bundled references. Try the prompt below with the plugin installed.*

**Why does my box fall through the floor?**

> My dynamic box falls through a static floor in Jolt Physics 5.7. Walk through both ShouldCollide filters in the bundled HelloWorld example. Which layer pairs should pass, and where should I log the values in my own code?

Share the object layers assigned to both bodies and your broad-phase layer mapping.

**Check the answer.** Compare the two filters in the [HelloWorld example](skills/jolt-physics/examples/hello-world.md). One checks an object layer against a broad-phase layer. The other checks two object layers. A rejected pair at either stage can explain the missing contact.

[Try another Jolt Physics example on Neural Softwares](https://ns.aions.click/plugins/jolt-physics/?utm_source=github&utm_medium=referral&utm_campaign=claude_plugins&utm_content=jolt-physics) · [Explore all three plugins](../../README.md)

## What it does

The `jolt-physics` skill loads when you ask about Jolt: setting it up, creating bodies and shapes, collision layers, wheeled vehicles, characters, determinism, building it, or using it from Godot or Unity. It answers from Jolt's own design document, setup example, vehicle sample and an index of every public header, rather than from memory.

## Contents

- `skills/jolt-physics/SKILL.md`: setup order, common pitfalls, vehicles, characters, engine integration
- `skills/jolt-physics/references/architecture.md`: Jolt's `Docs/Architecture.md`
- `skills/jolt-physics/references/api-changes.md`: breaking API changes by version
- `skills/jolt-physics/references/api-index.md`: every public header and the types it declares
- `skills/jolt-physics/examples/`: HelloWorld and the wheeled vehicle sample, as Markdown

Files copied from Jolt are © 2021 Jorrit Rouwe under the MIT license; both licences are in `LICENSE`.
