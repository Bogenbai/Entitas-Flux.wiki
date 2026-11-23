## Renaming a component
One component name fans out into a lot of generated API: `GameMatcher.CanAttack`, `entity.isCanAttack`, `AddCanAttack`, `ReplaceCanAttack`, `SafeRemoveCanAttack`, `CanAttackChanged`, `IAnyCanAttackListener` and the views implementing its `OnAnyCanAttack`… An IDE rename of the class (Shift+F6, F2) changes the class and leaves all of those behind, since the generated names come from the component's name. So rename the **component**, with one of the fronts below — or, with `Output = GenerationOutput.Files`, rename the class in the IDE and let [regeneration finish the job](Renaming-Components#shiftf6-then-regenerate--file-mode-only). They share one engine, so they agree on the result:

```cs
// before                                    // after
attacker.isCanAttack = true;                 attacker.isAbleToAttack = true;
GameMatcher.CanAttack                        GameMatcher.AbleToAttack
entity.hasCanAttackChanged                   entity.hasAbleToAttackChanged
public void OnAnyCanAttack(…)                public void OnAnyAbleToAttack(…)
```

### In the IDE — `[RenameTo]`
1. Mark the component:
   ```cs
   using Entitas.CodeGeneration.Attributes;

   [RenameTo("AbleToAttack")]
   [Game] public class CanAttack : IComponent { }
   ```
2. `Alt+Enter` on the attribute → **"Rename component 'CanAttack' to 'AbleToAttack' and update all usages"**. The class, every derived identifier, every usage in every assembly that references this one, and the attribute itself are dealt with in one step.
3. With `Output = GenerationOutput.Files`, the generated files are rewritten too, so the project compiles straight away; when Unity next gets focus, automatic generation moves them to their new names (`GameCanAttackComponent.cs` → `GameAbleToAttackComponent.cs`). Without Unity open, run `entitas-gen`.
4. Rename the component's file yourself if you want it to follow (`CanAttack.cs`, with its `.meta`). The two fronts below do that for you.

### In Unity — *Tools → Entitas → Rename Component…*
Type the component (`CanAttack`, `CanAttackComponent` or `My.Game.CanAttack`) and the new name. **Preview** lists the identifier map and every usage; **Rename** applies it, moves the component's `.cs` with its `.meta` (via `git mv` when tracked, so the asset GUID and history survive), regenerates the files in file mode, and refreshes.

### From a terminal
Run from the Unity project root:
```bash
# dry run: the identifier map, every usage, and the file move
dotnet Library/PackageCache/com.bogenbai.entitas-flux*/Tools~/entitas-rename.dll CanAttack AbleToAttack
```
```bash
# the same with -a applies it (and regenerates the files in file mode)
dotnet Library/PackageCache/com.bogenbai.entitas-flux*/Tools~/entitas-rename.dll CanAttack AbleToAttack -a
```
With a manual install the tool is at `Assets/Entitas/Entitas/Tools~/entitas-rename.dll`. Any .NET 6 or newer runs it.

| Option | Effect |
| --- | --- |
| `-a`, `--apply` | Write the changes (without it, nothing is written). |
| `-r`, `--root <dir>` | Where to look for the csproj. Defaults to the current directory. |
| `-p`, `--project <csproj>` | Use this csproj instead of searching for one. |
| `-s`, `--include-strings` | Also rewrite occurrences in string literals and comments. |
| `-k`, `--keep-file-name` | Don't rename the component's `.cs` file. |

### Shift+F6, then regenerate — file mode only
With `Output = GenerationOutput.Files`, a plain IDE rename of the component class is enough. The IDE renames the class and every reference to the type — the ones inside the generated files included — but those files still declare the old API (`isCanAttack`, `GameMatcher.CanAttack`, `IAnyCanAttackListener`, …), and your code still uses it. Regeneration notices before it deletes them: a generated file about to go that already references the renamed class gives the rename away. The guess is then checked by generating as if the class still had its old name, which has to reproduce the generated files on disk exactly. Then it asks:

- **In Unity** — automatic generation, or *Tools → Entitas → Generate* — a dialog: *"Component 'CanAttack' looks renamed to 'AbleToAttack' — update usages of isCanAttack, CanAttack, …?"*
  - **Update usages** rewrites them, in every assembly that references this one, and regenerates — all before Unity compiles anything.
  - **Regenerate only** regenerates without; those usages stop compiling.
  - **Not now** leaves everything as it is, and that assembly's generation waits for an answer: automatic generation logs a warning instead of asking again this session, *Tools → Entitas → Generate* asks again.
- **From a terminal**, `entitas-gen` prints the rename and every usage, writes nothing and exits 1. Re-run it with `--apply-renames` to update the usages and regenerate, or `--ignore-renames` to regenerate without.

Nothing is rewritten silently, nor when the guess is ambiguous: two components renamed before one regeneration, or a rename together with a component added or deleted. Generation then goes ahead as it always did and says so in a warning, and the old names are left to you — rename one component at a time (automatic generation does, one save at a time). A component deleted and another written from scratch is not a rename. A rename nothing uses is just regenerated, without a question. The component's own file is the IDE's business (Rider offers to rename it along with the class).

### Worth knowing
- **The attribute is inert.** Generation ignores it, so the project keeps compiling between marking a component and applying the rename. Mark five components today, rename them tomorrow.
- **Same-named members are safe.** A `monster.Health` on some unrelated class of yours is left alone: every usage is resolved through the compiler, not matched by text.
- **One component at a time.** There is deliberately no *Fix All*: each rename is planned against the current state of the code, so applying several at once would use stale positions.
- **After updating the DLLs, restart the IDE.** It keeps analyzer assemblies loaded in-process; until it restarts you may get the old ones (the quick fix silently disappears from `Alt+Enter`).
- The terminal and Unity fronts see the project as the `.csproj` files describe it. Unity's menu re-syncs them first; from a terminal, if a component seems missing, let Unity regenerate them (*Preferences → External Tools → Regenerate project files*).
