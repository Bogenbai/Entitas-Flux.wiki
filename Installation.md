## Installation

> **Requires Unity 2022.3+** (Roslyn 4.x, needed for the incremental source generator). Verified against 2022.3 LTS and Unity 6.

**Package Manager (recommended).** *Window → Package Manager → + → Install package from git URL*:

```
https://github.com/Bogenbai/Entitas-Flux.git#upm
```

or pin a version: `https://github.com/Bogenbai/Entitas-Flux.git#upm/v0.6.1`. Everything arrives configured — the analyzer DLLs already carry the `RoslynAnalyzer` label, so there is nothing to set up by hand.

<details>
<summary><b>Manual install</b> (no Package Manager)</summary>

Download the `Entitas-Flux-vX.X.X` archive from [Releases](https://github.com/Bogenbai/Entitas-Flux/releases) and copy its `Assets/Entitas/` over your project's `Assets/Entitas/`. Everything sits where the original Entitas distribution keeps it, so an existing install has its files replaced, not doubled:

```
// Assets/Entitas/Entitas:
Entitas.dll
Entitas.CodeGeneration.Attributes.dll
Entitas.Unity.dll
Entitas.VisualDebugging.Unity.dll
// Assets/Entitas/Entitas/Editor:
Entitas.Unity.Editor.dll
Entitas.VisualDebugging.Unity.Editor.dll
Images/                           ← hierarchy icons and the preferences header, found by label
// Assets/Entitas/Entitas/Analyzers:
Entitas.SourceGenerator.dll       ← the Roslyn source generator
Entitas.CodeFixes.dll             ← IDE quick fixes, e.g. [RenameTo]
// Assets/Entitas/Entitas/Tools~:
entitas-gen.dll, entitas-rename.dll, entitas-graph.dll, …  ← Unity ignores "~" folders
// Assets/Entitas/DesperateDevs, DesperateDevs/Editor, Sherlog:
DesperateDevs.*.dll, Sherlog.dll  ← third-party assemblies Entitas is built against
```

The analyzers come with their `.meta` — the `RoslynAnalyzer` label and no platform — which is what makes Unity hand them to the compiler. (Before 0.6.1 they had to be labelled by hand.) The other DLLs come without one, so an existing install keeps its own.

Upgrading an install from before 0.1.2? Delete `Entitas.Migration.dll` and `Entitas.Migration.Unity.Editor.dll` from `Assets/Entitas/Entitas/Editor/`. If an earlier archive left a `Sherlog.dll` in `Assets/Entitas/DesperateDevs/`, delete that one too.
</details>

Then add an `EntitasGeneration.cs` declaring your contexts and options — that one file is all the setup there is:

```cs
using Entitas.CodeGeneration.Attributes;

[assembly: ContextDefinition("Game")]    // the first one is the DEFAULT context
[assembly: ContextDefinition("Input")]
```

See [Configuring generation](Code-Generation#configuring-generation--entitasgenerationcs) for the rest of the options.

> **Coming from Entitas or an older Entitas-Flux?** Delete the old `Jenny/` folder, the `*.CodeGeneration.Plugins.dll`s, any `JennyRoslyn.properties`, any committed `Generated/` folders, and the Entitas DLLs previously copied into `Assets/`. None of them are used anymore, and a leftover copy will clash with the package.
