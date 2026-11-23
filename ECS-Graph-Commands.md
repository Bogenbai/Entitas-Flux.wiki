## Commands
These outputs come from the test fixture in `src/Entitas.Graph/tests/Fixture`.

`lifecycle` follows a component from creation to destruction, per root feature in execution order:
```text
$ entitas-graph lifecycle FurniturePlacedEvent
FurniturePlacedEvent  [Game, data, event]
  created by 1 · read by 1 · filtered by 0 · removed by 0 · destroyed by 1

GameplayFeature:
  #3    creates                PlaceFurnitureByRequestSystem  (FurnitureFeature)
  #10   reads                  UnlockAchievementSystem  (GameplayFeature)

LateFeature:
  #1    destroys               DestroyEventsSystem  (LateFeature)  — via created with Event + FurniturePlacedEvent; Ready by MarkEventsReadySystem
```

`who-creates` and `who-reads` give every site, with the system's place in the features. A `*` marks an inferred edge:
```text
$ entitas-graph who-creates Furniture
Furniture — created by 2 (1 direct, 1 inferred)
  PlaceFurnitureByRequestSystem  [Flag*]  FurnitureFeature #2, GameplayFeature order 3
      creates via Flag (FurnitureFactory.CreateFurniture)  Assets/Infrastructure.cs:32
  FurnitureFactory  [Flag]  [type]
      creates via Flag  Assets/Infrastructure.cs:32
```

`path` gives the shortest data-flow chain between two systems or components:
```text
$ entitas-graph path RequestPlacementSystem UnlockAchievementSystem
RequestPlacementSystem → UnlockAchievementSystem: 4 hops
  RequestPlacementSystem --creates--> PlaceFurnitureRequest  [EXTRACTED] via Add  Assets/Systems/FurnitureSystems.cs:17
  PlaceFurnitureRequest --read by--> PlaceFurnitureByRequestSystem  [EXTRACTED] via Get  Assets/Systems/FurnitureSystems.cs:38
  PlaceFurnitureByRequestSystem --creates--> FurniturePlacedEvent  [EXTRACTED] via Add  Assets/Systems/FurnitureSystems.cs:39
  FurniturePlacedEvent --read by--> UnlockAchievementSystem  [EXTRACTED] via AllOf  Assets/Systems/EventSystems.cs:15
```

`flow` answers "what happens after X" in one call. From a component it starts at the systems taking it, from a system at what that system writes. It follows hand-offs: a request or an event to the systems reading it, the change of a [`[Watched]`](https://github.com/Bogenbai/Entitas-Flux#watched-attribute) component to the systems reacting to its `XChanged` marker, and a component no entity keeps (`[Cleanup]`, or taken off every entity) to its readers. A reacting system whose group leaves the component out (`NoneOf`) takes its removal only, so an add does not reach it, and the answer counts it instead. Nor does a change reach a reacting system whose group needs a component the changed entity never gets: furniture is never a `Cat`, so when `FurnitureFactory.CreateFurniture` clears `Moving` on the furniture it builds, the cat animation reacting to `MovingChanged` is left out, and the answer says `+1 reacting to MovingChanged need Cat, which this entity never gets`. The tool leaves a system out only when that is certain: the entity is made right there or by a factory (also one called through an interface the project implements once, as injected factories are), handed to a helper by the writing system itself, one of a group's entities or the one a primary index finds; and the component is missing from everything such an entity can be made with and is put on entities nowhere but where they are made. A component an existing entity can get later, such as an animator a view adds, keeps the system in, and so does any entity whose origin is not known. State a system writes, and hubs like `Id` or `Event`, are listed on an `also, not followed` line. Each system and component is expanded once and referred to after that. `--depth` counts system hops (default 4, at most 8).

Every step says when its system sees the data, counted from the system above it under one root feature: `same frame` when it runs after that system, `next frame` when it runs before it. A cleanup system runs after every execute system of its root, whatever its number. A reader whose group also requires `Ready`, which `MarkEventsReadySystem` adds to every event at the start of the next frame, waits for it; the tool takes that from the event's inferred destroy (`created with Event + X; Ready by MarkEventsReadySystem`). The same goes for any component a reader's group requires that the new entity carrying a request is made without: the reader runs after the system that adds it (`next frame (waits for Stamp from StampParcelsSystem #9)`). When that component is added after an `await` (or a coroutine's `yield`), anywhere on the way from a system to the code adding it, or outside the systems, no frame can be told: furniture restored after a cancelled placement gets its `View` only once its asset has loaded, so the system taking it out says `frame unknown (waits for View, added after an await)`. A reader that destroys or removes a request only under a condition, when nothing takes it otherwise, leaves it there until the condition holds, so the line says so and the steps after it lose their `[+N]`: `read+destroyed by ChangeHueByRequestSystem … next frame [+2], destroys it only once target != null && target.hasHueAnimator (HueAnimator can arrive after an await)` — `is added only` when every way is late; only what the condition waits for is named, not what it waits to go. A condition on something the reader sets itself is no wait. A reaction is marked when the call making the change may also take off what the reactor needs: `reacted to by CatsAnimationSystem (the same call may take off CatAnimator, which it needs)`. A step is `frame unknown` when its system runs under another root, when the start is created outside the systems (by a window, say), or when a system in between may remove the data first. It is `never sees it` when the generated cleanup clears a `[Watched]` marker before the reacting system runs; when that system reacts to other changes too, the note names them, since one of those may start it instead: `never sees it (RemoveCookingChangedGameSystem #308 clears CookingChanged first; other trigger: ProductStandAnimatorChanged)`. `[+N]` adds the frames up from the step marked `[+0]`. Each hand-off also says where it ends: who destroys or removes it, which cleanup clears the marker, or that nothing does. Under a system, hand-offs that lead further come before those that end with their takers. Takers that hand nothing on (a sound, a statistic) come last. Once an answer passes 95% of the budget, the `also, not followed` lines go first; if it is still too long, the takers that hand nothing on share one line per hand-off, so the main chain is cut last. A system that runs under several roots is followed under the first, and the others are noted only where a frame differs.

A create or remove that happens only under a condition says which, in the code's own words: `creates CoinsSpentEvent [event] (if till.Till < 0)`, and for the `else` branch `(if !(till.Till < 0))`. It names every condition around the line in its method, outermost first: an `if` or `else`, a `case`, `?:`, `&&`, `||`, `?.`, a `catch`, an `if (…) continue;` before it, and the argument that decides whether a lambda runs. That is `when:` in `.With(x => x.isExcludedFromEarningsRate = true, when: request.isExcludedFromEarningsRate)`: the helper's body runs the lambda only `if (when)`, so the argument passed for `when`, by name or by position, is the condition. Whatever the parameter is called: `.Apply(x => …, gate: c)` is conditional on `c` when `Apply` says `if (gate) apply(self);`, `.Unless(x => …, skip: c)` on `!c` when it returns early `if (skip)`, and a helper that runs the lambda either way adds no condition. A helper that stores the lambda or hands it on adds none either. Only a helper from a DLL, whose body the tool cannot read, goes by the parameter's name: `when`, `if`, `condition`, `onlyIf` or `predicate`. A private method called only under conditions passes them on to what it writes: `Execute` calls `PayForCart()` only if the cart has items and can be paid for, so `PayForCart`'s writes say `(if itemCount > 0 && _cartQuery.CanAfford())`, and so do those of the private methods it calls, up to three calls deep. One call to it without a condition, the method handed out as a delegate (`OnAdded += Pay`), or a method other code can call (anything not private, a Unity message such as `OnEnable`, an attributed method), and its writes count as unconditional. What a call passes decides the branches of the helper it calls: `CatFactory.CreateCat(snapshot)` adds `WornHatGuids` only in `case Worker`, so a spawner passing a snapshot built with `RoleTypeId.Customer` is not credited with it, and one built with `RoleTypeId.Worker` creates it without the `case`. A `case X when c` that matches leaves `c`. The value is followed from a constant (an enum member, a literal, a `const`, `nameof`) through parameters handed on to further helpers, locals, what a project method returns, and the fields and auto-properties an object is built with, as long as nothing assigns them afterwards. Where it is not certain (a parameter or local assigned anywhere in its method, a field written outside its constructors and object initializers, an earlier `case` that may take the value), the clause stays as written. Enum members are written without their type (`currencyTypeId == Coins`, `case Worker`), unless the clause has another name like it (`_kind == Kind.One && _shape == Shape.One`). Past 70 characters the tail is cut, innermost first: ` && …` says more conditions follow. A guard a method starts with (`if (!ready) return;`) does not count, because every line after it shares it. A line with several sites is conditional only when all of them are, and sites in an `if` and in its `else` keep only what they share. `explain` and `who-creates` show the same condition on their lines.

What a system writes by calling a factory or a helper goes on one line after the system's own writes: `by calling FurnitureFactory.CreateFurniture: creates 31 (ChangeHueRequest, Cooking, RescanPathfindingRequest, …)`. The system creates them, by making that call, and the line carries the call's condition when it has one. Requests and events made that way are followed under that line. A `[Watched]` change made that way is followed when the call replaces, removes or flags the component and some system reacts to it, also when that system never sees the change: `flow HireRequest` lists `removes Interacting` under `by calling CatFactory.ConvertToWorker`, with `CatsAnimationSystem … never sees it`, because the generated cleanup clears the marker first. An `AddX` there sets the initial value of what the factory builds, so it is only named.
```text
$ entitas-graph flow CommitCartSystem
flow CommitCartSystem  [system; ShopFeature #4, GameplayFeature order 15] — 3 systems, 2 hops; frames under GameplayFeature
  each frame is counted from the system above; [+N]: frames after the step marked [+0]
CommitCartSystem  #15 (ShopFeature) [+0]  Assets/Systems/ShopSystems.cs:55
  removes Unpaid  [Watched → UnpaidChanged]  ShopSystems.cs:64
    reacted to by SendPurchaseEventOnPaidSystem  #16 (ShopFeature)  same frame [+0]  ShopSystems.cs:75
      creates ItemPurchasedEvent  [event]  ShopSystems.cs:83
        read by CountPurchasesSystem  #17 (ShopFeature)  next frame (waits for Ready from MarkEventsReadySystem #1) [+1]  ShopSystems.cs:94
        ends: destroyed by DestroyEventsSystem*  LateFeature #1  (created with Event + ItemPurchasedEvent; Ready by MarkEventsReadySystem)  EventSystems.cs:54
      also, not followed: creates Receipted, Event*
    ends: UnpaidChanged cleared by RemoveUnpaidChangedGameSystem  not in any feature, generated
```
With conditions and a factory:
```text
$ entitas-graph flow OpenShopSystem
flow OpenShopSystem  [system; ShopFeature #10, GameplayFeature order 21] — 4 systems, 2 hops; frames under GameplayFeature
  each frame is counted from the system above; [+N]: frames after the step marked [+0]
OpenShopSystem  #21 (ShopFeature) [+0]  Assets/Systems/ShopSystems.cs:153
  creates Till  [transient]  ShopSystems.cs:166
    read+removed by SettleTillSystem  #22 (ShopFeature)  same frame [+0]  ShopSystems.cs:177
      creates CoinsSpentEvent  [event]  (if till.Till < 0)  ShopSystems.cs:184
        read by CountCoinsSystem  #24 (ShopFeature)  next frame (waits for Ready from MarkEventsReadySystem #1) [+1]  ShopSystems.cs:210
        ends: destroyed by DestroyEventsSystem*  LateFeature #1  (created with CoinsSpentEvent + Event; Ready by MarkEventsReadySystem)  EventSystems.cs:54
      creates CoinsEarnedEvent  [event]  (if !(till.Till < 0))  ShopSystems.cs:186
        read by CountCoinsSystem  #24 (ShopFeature)  next frame (waits for Ready) [+1]  ShopSystems.cs:211  (see above)
        ends: destroyed by DestroyEventsSystem*  LateFeature #1  (as above)  EventSystems.cs:54
      also, not followed: creates Event*; removes Till
  by calling ShopkeeperFactory.Create: creates 3 (ShopOpenedEvent, Event, Shopkeeper)  (if _keepers.count == 0)  Infrastructure.cs:65
    creates ShopOpenedEvent  [event]  Infrastructure.cs:66
      read by GreetCustomersSystem  #23 (ShopFeature)  next frame (waits for Ready) [+1]  ShopSystems.cs:197
      ends: destroyed by DestroyEventsSystem*  LateFeature #1  (as above)  EventSystems.cs:54
```
On a 2000-file project, `flow CommitCartRequest` takes ~1 850 tokens, without its `also` lines. It shows the payment reaching the wallet the next frame, because `ChangeCurrencyByRequestSystem` runs at #187 and the cart is committed at #200. The purchase events follow in the same frame, through the systems reacting to `Unpaid`. The coins-spent statistic is updated two frames after the commit, if coins were spent: `CoinsSpentEvent` is created only when the amount is negative, `CoinsEarnedEvent` only when it is positive. `flow PlaceFurnitureRequest` takes ~1 800 tokens; the ~50 components the handler sets through `FurnitureFactory.CreateFurniture` are one line, under which the factory's requests and `[Watched]` changes are followed.

`systems-of` lists what a feature runs, in order, with nested features expanded:
```text
$ entitas-graph systems-of GameplayFeature
GameplayFeature (root) — 24 systems
    1. MarkEventsReadySystem  [Execute]
    2. FurnitureFeature (feature)
         1. RequestPlacementSystem  [Execute]
         2. PlaceFurnitureByRequestSystem  [Execute]
         3. CountFurnitureSystem  [Execute]
    …
```

`query` answers a question in words with the connected piece of the graph around it, like Graphify's `query`. The nodes whose names match the words best are the seeds (`--limit`, default 5). Names are matched word by word, by stem, so `placement` finds `PlaceFurnitureByRequestSystem` and `FurniturePlacedEvent`, `cat` does not find `Indicator`, and words like `how`, `does` and `on` are skipped. A word in the name counts for more than one in the namespace, which every system of a feature shares. Among names that match equally, a system whose own code names the words its name lacks comes first: it creates or removes a component named with them, or, a weaker sign, its groups collect one. So `query order paid` seeds `PayForOrdersByRequestSystem`, whose name says only "orders" but which creates `OrderIsPaidEvent` and sets `Paid`, and the head says why: `PayForOrdersByRequestSystem (creates OrderIsPaidEvent, Paid)`. Only the system's own lines count, and only components whose own names have the words: not what a factory or a query does for it, not a factory itself (it sets every component of what it builds), not a hub such as `Cat`, and not what it destroys, so a generic `DestroyEventsSystem` gains nothing from the events it is credited with. Then the name with the fewest other words wins (`PlaceFurnitureByRequestSystem` before `EndFurniturePlacementOnBuildModeStopSystem`), then the one with more edges written in its own code. A reader of an event already among the seeds gets no seed of its own unless its name matches a word the event does not; it is one step out from the event anyway. So on a 2000-file project, `query hire worker` seeds `WorkerHiredEvent` together with `HireRequest` and `HireByRequestSystem`, where hiring starts, and not the three systems named after the event, such as `SendWorkerHiredAnalyticsSystem`. From the seeds it walks data flow two steps out (`--depth`, 1 to 4): a component leads to whoever creates, reads or destroys it, a system to the components it touches. Each node lists its links to the nodes after it, so every edge appears once, on the side nearer the seeds. Feature registration is not walked; it shows as the system's place. A hub is a node with more than 40 neighbours over edges written in the code: an `Id`, a position, a factory. It is reached but not walked through, and marked as such. Inferred edges do not count toward a hub, because a system whose factory call adds 50 components is often the very system the question is about. Link lines name the file; a system's header carries its full path.
```text
$ entitas-graph query placed event --limit 1
query "placed event": 12 nodes match; seeds: FurniturePlacedEvent (also: PlaceFurnitureByRequestSystem, RequestPlacementSystem, Event, DestroyEventsSystem, PlaceFurnitureRequest, MarkEventsReadySystem, … 5 more)

Seeds:
  FurniturePlacedEvent  [component; Game, data, event]
    created by PlaceFurnitureByRequestSystem  via Add  FurnitureSystems.cs:39
    read by UnlockAchievementSystem  via AllOf  EventSystems.cs:15
    destroyed by DestroyEventsSystem  via Destroy* (created with Event + FurniturePlacedEvent; Ready by MarkEventsReadySystem)  EventSystems.cs:54

1 step out:
  PlaceFurnitureByRequestSystem  [system; FurnitureFeature #2, GameplayFeature order 3]  Assets/Systems/FurnitureSystems.cs:22
    creates Event  via Flag* (CreateEntity.Event)  Infrastructure.cs:21
    creates Health  via Add* (FurnitureFactory.CreateFurniture)  Infrastructure.cs:33
    …
    reads PlaceFurnitureRequest  via Matcher, Get  FurnitureSystems.cs:31
  DestroyEventsSystem  [system; LateFeature #1, LateFeature order 1]  Assets/Systems/EventSystems.cs:41
    reads Event  via AllOf  EventSystems.cs:48
    …
  UnlockAchievementSystem  [system; GameplayFeature #3, GameplayFeature order 10]  Assets/Systems/EventSystems.cs:6
    reads Ready  via AllOf  EventSystems.cs:16

2 steps out:
  Event  [component; Game, flag]
  …
```
When the whole subgraph does not fit the budget, the walk follows only each node's strongest links: to a seed, written in the system itself rather than inferred through a factory, to a request or an event, to what the words name. So the part that fits is still one connected piece, and a `… N more links` line counts the rest. On a 2000-file project, `query furniture placement` seeds the system that places furniture with its request and its event, then the systems that cancel and place a piece, followed by the readers of that event and the systems that create the request, in ~2000 tokens. Words that match nothing exit with 4 and the labels closest to them.

| Command | Answers |
| --- | --- |
| `build` | Builds the graph and writes `graph.json`, `GRAPH_REPORT.md` and `graph.html`. |
| `who-creates <Component>` / `who-reads <Component>` | Every site that creates it, or reads, reacts to or filters on it. |
| `lifecycle <Component>` | Create → read → remove/destroy, per root feature in execution order. |
| `systems-of <Feature>` | The systems a feature runs, in order. |
| `explain <Name>` | One node and every connection it has; for a system, also who else reads the requests it handles. |
| `path <A> <B>` | The shortest data-flow chain from A to B. |
| `flow <Component\|System>` | What happens after it: the systems its requests, events and `[Watched]` changes reach, as a tree, each step labelled same frame, next frame or frame unknown. |
| `query <words…>` | The connected subgraph around the nodes the words match best: seeds first, then what is one and two data-flow steps away. |
| `report` | Prints `GRAPH_REPORT.md`. |
| `diff <old.json> [<new.json>]`, `diff --ref <git-ref>` | What changed in the data flow between two versions: the edges each component gained and lost, systems added, removed and moved, findings. See [below](ECS-Graph-Commands#comparing-two-versions--diff). |
| `install` | Tells the project's AI assistant to use these commands: a short block in `CLAUDE.md` (and `AGENTS.md`), see [For AI coding assistants](ECS-Graph-for-AI-Assistants). |
| `uninstall` | Takes that block out again. |

Names may drop the `Component` suffix. The `XChanged` marker of a [`[Watched]`](https://github.com/Bogenbai/Entitas-Flux#watched-attribute) component is no node of its own; its name stands for the component. `who-reads XChanged` lists the systems reacting to X's changes, `who-creates XChanged` whoever adds or removes X, `lifecycle XChanged` both in execution order, and `explain`/`path` take it as X. Wherever a system creates or removes a `[Watched]` component, `explain` and `query` name the systems reacting to it on that line (`removes Unpaid … → reacted to by …`), and `who-creates`, `who-reads` and `lifecycle` of the component list them at the top. A name that matches several nodes is never guessed: the tool lists them and exits with 3; an unknown name exits with 4 and suggestions. The queries reuse `graph.json` and rebuild it first when a `.cs` file is newer.

**Every answer is capped at about 2000 tokens** (`--budget`; `0` turns the cap off). Most answers are far below it: on a 2000-file project, `who-reads` of an event is ~400 tokens. But a component most of the code touches (an `Id`, a position) has hundreds of readers, and uncapped `who-reads` of one was ~23 000 tokens. An answer over the budget starts with a summary of its shape (by feature, by root, or by relation), lists the entries that fit, and says what it left out. Here the same answer is cut on purpose, with a tiny budget:
```text
$ entitas-graph who-reads Selected --budget 40
Selected — read by 4 (4 direct, 0 inferred)
  reacted to by (through SelectedChanged, on every add, replace or remove): HighlightOnSelectedSystem
  by feature: FurnitureFeature 3, (unregistered) 1
  SelectSystem  [NoneOf]  FurnitureFeature #4, GameplayFeature order 5
      filters via NoneOf  Assets/Systems/FurnitureSystems.cs:63

… 3 more systems and types not shown — the answer is capped at ~40 tokens (--budget 0 prints everything).
```

| Option | Effect |
| --- | --- |
| `-r`, `--root <dir>` | Unity project root (default: current directory). |
| `-p`, `--project <csproj>` | The project declaring the contexts (default: found under the root). |
| `-o`, `--out <dir>` | Output folder (default: `entitas-graph-out` in the root — `install` adds it to `.gitignore`). |
| `--request-suffix <s>`, `--event-suffix <s>` | How requests and events are recognised by name (default: `Request`, `Event`). Where no name matches, they are recognised by structure. |
| `--budget <tokens>` | Cap each answer at about this many tokens (default: 2000; `0` = no cap). |
| `--limit <n>` | Seed nodes for `query` (default: 5). |
| `--depth <n>` | Steps `query` walks from the seeds (1 to 4, default: 2); system hops `flow` follows (1 to 8, default: 4). |
| `--no-html` | Skip `graph.html`. |
| `--ref <git-ref>` | For `diff`: build a side from this branch or commit (through `git archive`; the checkout is not touched). Once: the old side, against the working tree. Twice: old, then new. |
| `--commit <commit>` | For `diff`: the commit's first parent against the commit. |

## Comparing two versions — diff
A code review shows which files changed. It does not show that three systems stopped reading one event and now read another. `diff` shows that: the edges each component gained and lost, the systems added, removed or moved, and the report findings that appeared or went away.
```bash
entitas-graph diff --ref main              # the working tree against a branch or commit
entitas-graph diff --ref main --ref topic  # one branch or commit against another
entitas-graph diff --commit 49904c1d       # what one commit changed: its first parent against it
entitas-graph diff old.json [new.json]     # two saved graphs; new defaults to the current project
```

`--ref` builds a graph from that commit's sources. They are taken with `git archive` into a temporary folder, which is deleted afterwards, on Ctrl+C too. Your checkout, index and stashes stay as they are, and nothing is written into the project. The `.csproj` lists today's files, so the tool maps it to the commit. It drops the files the commit does not have yet. It adds the files the commit had and that are gone now, when they sat in or below a folder of the same assembly (no `.asmdef` and no `Editor` folder in between). With two refs it maps the `.csproj` to each commit separately. References and defines come from today's `.csproj` and `Library/`, for both sides. On a 2000-file project a `diff --ref` takes about 4 s, or 6 s when the current graph has to be rebuilt as well. Two refs are built in parallel, in about 5.5 s.

`--commit X` is short for `--ref X^ --ref X`. A single `--ref X^` compares with the working tree, so it shows what X changed only until a later commit touches the same code; `--commit` shows it at any time. A merge commit is compared with its first parent, and the answer says so. A root commit has no parent and is an error.

Here is what one commit in a production project changed — it made three statistics systems count purchases instead of placements:
```text
$ entitas-graph diff --commit 49904c1d
old: 49904c1d^ (commit 3afbaa9cc5)
new: 49904c1d (commit 49904c1de3)
nodes: none added or removed
edges: reads +3 −8
6 components changed · 0 registrations moved · findings unchanged

Components (6):
  FurnitureAddedToCafeEvent  −3
    − read by UpdateFurniturePlacedStatSystem (AllOf)
    − read by UpdatePlantsPlacedStatSystem (AllOf, Get)
    − read by UpdateWallDecorationsPlacedStatSystem (AllOf, Get)
  ShopPurchaseEvent  +3
    + read by UpdateFurniturePlacedStatSystem (AllOf, Get)
    + read by UpdatePlantsPlacedStatSystem (AllOf, Get)
    + read by UpdateWallDecorationsPlacedStatSystem (AllOf, Get)
  Id  −2
    − read by UpdatePlantsPlacedStatSystem (EntityIndex)
    − read by UpdateWallDecorationsPlacedStatSystem (EntityIndex)
  …
```

An edge is its source, target and relation. A moved line, a read moved into a helper or a different `via` is not a change. Components with the most changes come first. A `*` marks an inferred edge, followed by what it went through. Systems, features and other types are listed as `+ X  FurnitureFeature #5`, `− Y  (was FurnitureFeature #7)` and `~ Z: FurnitureFeature #3 → #4`. A system counts as moved only when its features changed or its order among its siblings did. Inserting one system renumbers every system after it, so the merely renumbered are counted on one line, not listed. The diff goes through the same token budget as every other answer. A cut diff names everything that changed right after the counts.
