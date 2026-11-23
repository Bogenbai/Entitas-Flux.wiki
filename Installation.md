## Installation

> **Requires Unity 2022.3+** (Roslyn 4.x, needed for the incremental source generator). Verified against 2022.3 LTS and Unity 6.

**Package Manager (recommended).** *Window → Package Manager → + → Install package from git URL*:

```
https://github.com/Bogenbai/Entitas-Flux.git#upm
```

or pin a version: `https://github.com/Bogenbai/Entitas-Flux.git#upm/v0.1.0`. Everything arrives configured — the analyzer DLLs already carry the `RoslynAnalyzer` label, so there is nothing to set up by hand.

<details>
<summary><b>Manual install</b> (no Package Manager)</summary>

Download the `Entitas-Flux-vX.X.X` archive from [Releases](https://github.com/Bogenbai/Entitas-Flux/releases) and copy the DLLs, which are organized by destination folder:

```
// Assets/Entitas/Entitas:
Entitas.dll
Entitas.CodeGeneration.Attributes.dll
Entitas.Unity.dll
Entitas.VisualDebugging.Unity.dll
// Assets/Entitas/DesperateDevs:
DesperateDevs.*.dll               ← third-party assemblies Entitas is built against
Sherlog.dll
// Assets/Entitas/DesperateDevs/Editor:
DesperateDevs.Unity.Editor.dll    ← the editor assemblies below need it
// Assets/Entitas/Entitas/Editor:
Entitas.Migration.dll
Entitas.Migration.Unity.Editor.dll
Entitas.Unity.Editor.dll
Entitas.VisualDebugging.Unity.Editor.dll
// Assets/Entitas/Entitas/Analyzers:
Entitas.SourceGenerator.dll      ← the Roslyn source generator
Entitas.CodeFixes.dll            ← IDE quick fixes, e.g. [RenameTo]
// Assets/Entitas/Entitas/Tools~:
entitas-gen.dll, entitas-rename.dll, …  ← run by the editor; Unity ignores "~" folders
```

**The analyzer DLLs are special.** Select **both** `Entitas.SourceGenerator.dll` and `Entitas.CodeFixes.dll` in Unity, and in the Inspector: add the asset label **`RoslynAnalyzer`**, and uncheck **all** platforms under "Select platforms for plugin" (Any Platform off, Editor off). Apply. This is what makes Unity feed them to the compiler instead of trying to load them as managed plugins.
</details>

Then add an `EntitasGeneration.cs` declaring your contexts and options — that one file is all the setup there is:

```cs
using Entitas.CodeGeneration.Attributes;

[assembly: ContextDefinition("Game")]    // the first one is the DEFAULT context
[assembly: ContextDefinition("Input")]
```

See [Configuring generation](Code-Generation#configuring-generation--entitasgenerationcs) for the rest of the options.

> **Coming from Entitas or an older Entitas-Flux?** Delete the old `Jenny/` folder, the `*.CodeGeneration.Plugins.dll`s, any `JennyRoslyn.properties`, any committed `Generated/` folders, and the Entitas DLLs previously copied into `Assets/`. None of them are used anymore, and a leftover copy will clash with the package.
