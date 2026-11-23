## Code generation
Entitas-Flux generates the whole ECS API — contexts, entities, matchers, component accessors, events, and the cleanup/watched systems — at **compile time** with a Roslyn [incremental source generator](https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/source-generators-overview). It replaced the old Jenny pipeline, so:

- **No separate generation step.** The generator runs inside the C# compiler on every build.
- **No committed `Generated/` folders** by default. The generated code lives in the compiler's output, not on disk — unless you [ask for files](Generated-Code-as-Files).
- **Components are discovered from the compilation** — any class implementing `IComponent`, plus its context/`[Watched]`/`[Unique]`/etc. attributes. No external config files.
- **IDE-native.** Rider/Visual Studio see the generated API immediately; Cmd/Ctrl-click navigates straight into it.
- **Incremental.** Generation is keyed on the components, their attributes and your generation config — nothing else. Editing a method body or a comment re-runs nothing.
- **Loud when it breaks.** Failures are reported where you can see them instead of leaving a hole in the API for you to find via a hundred errors in your own code — see [Diagnostics](Code-Generation#diagnostics).

> Want the generated code on disk as ordinary files — for navigation, external code-analysis tools, diffs or breakpoints? Set `Output = GenerationOutput.Files`: see [Generated code as files](Generated-Code-as-Files). Same code, same generator.

### Where components live

**All components must live in the assembly that declares the contexts.** Generation runs
per assembly, into the one with the `[assembly: ContextDefinition("…")]`, and components
anywhere else are not discovered — you get `ENT0003` instead of silence.

Systems, on the other hand, can live wherever you like: they only *use* the generated API,
so any assembly referencing the one that generated it works.

The reason is a C# rule rather than a decision: the generated `GameEntity` is a partial
class, and a partial class cannot be extended from another assembly. Lifting this needs a
different shape of generated API (extension methods) and component indices assigned at
runtime instead of compile time — a rewrite of the runtime, not a setting. If you split a
Unity project into asmdefs, keep the components together with the contexts and put the
feature code around them.

### Component indices are not stable

`GameComponentsLookup.Health` is a compile-time constant, and the numbers are handed out
alphabetically within a context. Adding a component shifts the index of every component
after it in the alphabet.

That is fine for everything the framework does with them, but it means **the numbers must
never be persisted** — not in save files, not on the wire, not in assets. Store the
component's type or name and resolve it at load time. A save written before adding
`ArmorComponent` and read after it would silently deserialize into the wrong components.

### Diagnostics

| ID | Severity | Meaning |
| --- | --- | --- |
| `ENT0002` | Warning | This assembly declares components but no context, so **nothing is generated for them**. Quick fix: *Declare the "Game" context for this assembly*. |
| `ENT0003` | Warning | This component is in a different assembly than the contexts, so **nothing is generated for it** — see [Where components live](Code-Generation#where-components-live). No quick fix: declaring a context here would generate a second, parallel set of contexts instead of helping. |
| `ENT0001` | Warning | A component is marked `[RenameTo("…")]` and the rename has not been applied yet — see [Renaming a component](Renaming-Components). |
| `ENT0004` | Warning | `Output = GenerationOutput.Files`, and the generated files no longer match the components (missing, outdated, or no longer generated). Regenerate: *Tools → Entitas → Generate*, or `entitas-gen`. |
| `ENT0005` | Warning | Files written by the file mode are still in an assembly that generates with the source generator. The generator stands down until they are gone — otherwise every type would be defined twice. *Tools → Entitas → Generate* deletes them. |
| `ENT0100` | Error | A generator threw; it names itself and the reason. The API it owns will be missing. |
| `ENT0101` | Error | Entitas could not build its data model from the assembly. Nothing was generated. |

`ENT0002` exists because generation is opt-in: without an `[assembly: ContextDefinition("…")]` the generator emits nothing at all, and that silence used to be the most confusing way to meet this framework — you write a component, `GameEntity` does not exist, and nothing says why. Assemblies that merely *use* the generated API (a systems asmdef, a test assembly) declare no components and are left alone.

## Configuring generation — EntitasGeneration.cs
Create one file (any name) with assembly-level attributes. This replaces the old `JennyRoslyn.properties`. Example:
```cs
using Entitas.CodeGeneration.Attributes;

[assembly: ContextDefinition("Game")]    // the first one is the DEFAULT context
[assembly: ContextDefinition("Input")]
[assembly: ContextDefinition("Meta")]

[assembly: EntitasGeneration(EntityApi = EntityApiStyle.Atomic, IgnoreNamespaces = true)]
```
With **no** attributes present at all, you get the canonical default (Plain entity API, namespaces kept, every built-in generator on).

### Contexts — `[ContextDefinition("Name")]`
Declares a context; repeat it for each one. The **first** declared context is the default for components that don't specify a context attribute (e.g. a plain `[Game]`-less component). Replaces Jenny's `Contexts = Game, Input, …`.

### Options — `[EntitasGeneration(...)]`
| Option | Default | Effect |
| --- | --- | --- |
| `EntityApi` | `EntityApiStyle.Plain` | `Atomic` gives single-field components the simplified `entity.CurrentHealth` accessor (see [Atomic components](https://github.com/Bogenbai/Entitas-Flux#atomic-components)). `Plain` keeps `entity.currentHealth.Value`. One or the other — never both. |
| `IgnoreNamespaces` | `false` | Drops the namespace from generated component names: `My.Game.Health` → `Health` instead of `MyGameHealth`. |
| `DebugHooks` | `false` | Emits runtime debug hooks on every `Add`/`Replace` so you can breakpoint a specific mutation — see [Debugging a mutation](Debug-Hooks). |
| `VisualDebugging` | `VisualDebuggingStyle.EntityGameObjects` | `SingleGameObject` debugs every context from one `Entitas Debug` GameObject instead of a GameObject per entity. |
| `Output` | `GenerationOutput.SourceGenerator` | `Files` writes the generated code to `.cs` files instead of generating it inside the compiler — see [Generated code as files](Generated-Code-as-Files). |
| `OutputPath` | `""` | Where `Files` writes, relative to the Unity project root (e.g. `"Assets/Code/Generated"`). Empty: a `Generated` folder next to the file declaring the first context. |

### Disabling built-in generators — `[DisableEntitasGenerator("X")]`
Repeatable. Removes any built-in generator whose class short-name matches `"X"` case-insensitively **or starts with** it (prefix match):
```cs
[assembly: DisableEntitasGenerator("Event")]            // all Event* generators
[assembly: DisableEntitasGenerator("ContextObserver")]  // just ContextObserverGenerator
```
> `[Event]` listener components are synthesized during discovery, so only disable `Event` generators in assemblies that don't use `[Event]`.
