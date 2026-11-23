# Entitas Flux

Guides for [Entitas Flux](https://github.com/Bogenbai/Entitas-Flux), a fork of [Entitas](https://github.com/sschmid/Entitas) with its code generated inside the compiler. The [README](https://github.com/Bogenbai/Entitas-Flux#readme) shows what the framework does. These pages explain how each part works.

**Getting started**
- [Installation](Installation): the Package Manager or a manual install, and the one file of setup.

**Code generation**
- [Code generation](Code-Generation): what the source generator does, where components must live, and the diagnostics it reports. It also covers configuring it with `EntitasGeneration.cs`: contexts, options and disabling generators.
- [Generated code as files](Generated-Code-as-Files): the same generator writing ordinary `.cs` files, regenerated on save in Unity, and from a terminal or CI.
- [Renaming components](Renaming-Components): `[RenameTo]` in the IDE, the Unity window, the CLI, and Shift+F6 followed by regeneration.
- [Debug hooks](Debug-Hooks): put a breakpoint on any component change and see which system made it.

**The ECS graph**
- [ECS graph](ECS-Graph): what `entitas-graph` records, what it writes, and what it cannot see.
- [ECS graph commands](ECS-Graph-Commands): `who-creates`, `who-reads`, `flow`, `query`, `explain`, `diff` and the rest, with real output.
- [ECS graph for AI assistants](ECS-Graph-for-AI-Assistants): token costs, and what `install` puts in `CLAUDE.md`.

What changed in each version is in the [changelog](https://github.com/Bogenbai/Entitas-Flux/blob/master/CHANGELOG.md).
