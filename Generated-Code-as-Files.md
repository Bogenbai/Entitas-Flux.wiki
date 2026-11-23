## Generated code as files — `Output = GenerationOutput.Files`
By default the generated API exists only inside the compiler. That is fast and needs no setup, but nothing outside the compiler can see it: an IDE's *Find Usages* on `AddHealth` or `GameMatcher.Health` struggles, tools that read source files (code graphs, linters, search) see none of it — a tree-sitter graph of a production project showed a component with 2 producers and 7 consumers as having none, because the link between them lives only in generated code. Ask for files instead:

```cs
[assembly: EntitasGeneration(Output = GenerationOutput.Files)]
// or choose the folder (relative to the Unity project root):
[assembly: EntitasGeneration(Output = GenerationOutput.Files, OutputPath = "Assets/Code/Generated")]
```

The generated code is then ordinary `.cs` files in your project, and the source generator stands down so nothing is defined twice. It is **the same code** — the same generator writes it; a file is what the source generator would have emitted plus one marker line — so switching is invisible to the rest of your code.

- **One file per component per context**, at the same paths the generator has always used: `Game/Components/GameHealthComponent.cs`, `Game/GameEntity.cs`, `Events/Interfaces/IAnyCoinsListener.cs`…
- **Only what changed is rewritten.** An unchanged component costs Unity no reimport and no recompile; line endings converted by a git checkout do not count as a change.
- **Nothing is left behind.** Rename or delete a component, or move `OutputPath`, and its files go too, with their `.meta` and any folder left empty.
- **Nothing that is not ours is touched.** Only files starting with the Entitas-Flux marker are ever overwritten or deleted.
- **Stable `.meta` files.** A new file's GUID is derived from its path, so two people generating the same component on two branches do not conflict.
- **Commit the files.** They are what the project compiles from now; CI builds and fresh clones need them.
- `OutputPath` must lie inside the folder of the assembly that declares the contexts (the same asmdef), or the files would compile into another assembly. Leaving it empty always satisfies this.

### In Unity
| Menu | What it does |
| --- | --- |
| *Tools → Entitas → Generate* | Brings the files up to date now. |
| *Tools → Entitas → Generate Automatically* | On by default: regenerates by itself when a file declaring components (or the config) changes. Remembered per project and per user (`UserSettings/`). |
| *Tools → Entitas → Check Generated Files* | Reports what is out of date without writing. |

Automatic generation finishes **before** Unity compiles the change, so a save costs one compilation that already has the new API: add a component and use it in the same save, delete one, change a field — one compile, no errors. It works like this: Unity notices the save within milliseconds and holds its asset database while `entitas-gen` runs (a refresh asked for meanwhile — Rider asks ~500 ms after a save, focusing Unity does too — simply waits), then releases it, and that refresh imports the component and its generated files together. On a ~2000-file project a run takes about 0.7 s; files that declare no component never trigger one, and a run that changes nothing costs no compile.

Unity has no hook between noticing a changed script and compiling it, so a change that reaches Unity before Entitas sees it — made while Unity was closed, or imported by a refresh that started first — is compiled once against the old generated files; Entitas then regenerates and starts the second compilation itself. With Unity closed, `entitas-gen` (for instance from a git `post-merge` hook) avoids even that.

Generation reads source, not compiled assemblies, so it works while the project does not compile — which is exactly when you need it (you just added a component and nothing uses its API yet, or you just renamed one).

The work is done by `entitas-gen`, which ships inside the package (`Tools~/`) and runs on the .NET runtime Unity itself ships — nothing to install.

### From a terminal or CI
Run from the Unity project root (it reads the `.csproj` files Unity's IDE packages write):
```bash
dotnet Library/PackageCache/com.bogenbai.entitas-flux*/Tools~/entitas-gen.dll           # UPM install
dotnet Assets/Entitas/Entitas/Tools~/entitas-gen.dll                                    # manual install
dotnet Assets/Entitas/Entitas/Tools~/entitas-gen.dll --check                            # CI: exit 1 when files are stale
```
| Option | Effect |
| --- | --- |
| `-r`, `--root <dir>` | Unity project root (default: current directory). |
| `-p`, `--project <csproj>` | Generate for this project only. Default: every project that declares a context. |
| `--check` | Write nothing; exit 1 when a generated file is missing, outdated or no longer generated. |
| `--apply-renames` | A component was [renamed in the IDE](Renaming-Components#shiftf6-then-regenerate--file-mode-only) and code still uses its old generated API: update those usages, then regenerate. Without it (or the next option) such a rename is printed, nothing is written, and the exit code is 1. |
| `--ignore-renames` | Regenerate anyway, leaving those usages to break. |
| `-v`, `--verbose` | List every file written or deleted, and where the time went. |

Any .NET 6 or newer runs it. Inside Unity, batchmode works too:
```bash
Unity -batchmode -projectPath . -executeMethod Entitas.Unity.Editor.Generation.EntitasCodeGeneration.GenerateFromCommandLine -quit
Unity -batchmode -projectPath . -executeMethod Entitas.Unity.Editor.Generation.EntitasCodeGeneration.CheckFromCommandLine -quit
```
(Unity refuses to run `-executeMethod` on a project that does not compile unless you add `-ignoreCompilerErrors`; `entitas-gen` has no such restriction.)

### Going back
Remove `Output = GenerationOutput.Files` and run *Tools → Entitas → Generate* once (automatic generation does it for you): the generated files are deleted and the source generator takes over. Until they are gone it reports `ENT0005` instead of defining every type a second time.

> **Do not edit generated files** — the next generation overwrites them. That includes renaming a generated member such as `AddHealth` in the IDE: the file is rewritten from the component's name, the old name comes back, and every usage you renamed breaks. Rename the component instead: see [Renaming components](Renaming-Components).
