## Debugging a mutation — DebugHooks
Previously you'd open the generated `ReplaceX()` method, add `if (id == 123)`, and drop a breakpoint. With compile-time generation there's no file to edit, so enable hooks instead:
```cs
[assembly: EntitasGeneration(/* ..., */ DebugHooks = true)]
```
Now every generated `Add`/`Replace` calls a runtime delegate. Subscribe once (e.g. from a bootstrap) and put your breakpoint inside the handler:
```cs
using Entitas;

EntitasDebugHooks.OnReplace = (entity, index, value) =>
{
    if (index == GameComponentsLookup.CurrentHealth && entity is GameEntity ge && ge.isPlayer)
    {
        // ← breakpoint here. `value` is the new value; the call stack shows WHICH system did it.
    }
};
```
- Works even with `ENTITAS_DISABLE_REACTIVITY` + atomic — the hook fires from inside `ReplaceX` *before* the in-place value mutation, where component-change events don't.
- `EntitasDebugHooks` lives in the runtime (not generated code), so the IDE always resolves it — no fiddling with partial methods.
- A `null` handler costs a single null-check. **Turn `DebugHooks` off for release builds.**
