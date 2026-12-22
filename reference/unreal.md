# ub-mode for Unreal Engine C++

How each ub-mode principle applies to an Unreal Engine C++ project. Project-agnostic: module names, test locations and build targets come from the project's own instructions, never from this file. The tool gates' state is in `gates-unreal.md`.

## Gate order

1. **Full UHT + UBT build** of the affected modules. Not Live Coding: it can hide header and reflection changes.
2. **Tests** (see TDD below).
3. **Quality gates:** see `gates-unreal.md` for which of crapper / dryer / mutator currently support C++.

Batch edits per build. Each compile cycle costs minutes. A change is done when the build succeeds and the tests pass — compiling alone is not done.

## First Make it Work

### TDD
- Default test framework: Automation Specs (`BEGIN_DEFINE_SPEC` / `END_DEFINE_SPEC`), or `IMPLEMENT_SIMPLE_AUTOMATION_TEST` where specs are not used.
- Where tests live is a project decision. Read it from the project's instructions. Plugin tests stay in the plugin's own test module.
- "See it fail" means it fails on an assertion. A compile error is not a valid red.
- A test that needs a world is an integration test. Keep it for the seam.

### Honest test impractical
- Usually the logic is buried in an Actor or Component lifecycle. Extract the decision into a pure function or a plain C++ struct, testable without a world. Test the pure part directly.

### Foundational Thinking and Model the Domain
- Use `UENUM(BlueprintType)` enum classes, `FGameplayTag` with `meta=(Categories=...)`, and `USTRUCT` value types as the domain vocabulary.
- The glossary lives in the project's own docs.

### Type System Discipline / Do not silence the compiler
- Enforce value ranges in code, at the boundary, where data enters. `ClampMin`/`ClampMax` and `EditCondition` only shape the editor UI — C++ can still write any value.
- `TOptional` and enum class make absence and state explicit in the type.
- `TObjectPtr` is a GC-tracked reference, not a validity check.
- Forbidden workarounds: `PRAGMA_DISABLE_*_WARNINGS`, `#pragma warning(disable)`, `// NOLINT`, `const_cast` to get past a type error, edits to generated code, UHT or UBT workarounds that hide a real problem.

### Boundary Discipline
- Boundaries in UE: DataAssets, DataTables, config files, save games, RPCs, and Blueprint-callable entry points.
- Validate at entry: `IsDataValid`, `PostLoad`, RPC `_Validate`, the first line of a `BlueprintCallable`.
- Inside, trust the data. `check()` for invariants where the boundary guarantees the condition and violation is a programming error — it is fatal in every build, including Shipping. `ensure()` where execution can recover and should report. Neither replaces removing a repeated `if (!IsValid(X)) return;` whose cause is a lifetime bug.

### Redesign and Subtract Before You Add
- Scattered null and `IsValid` early-outs are the most common UE complexity. Remove them where the boundary already guarantees the value.

### Separate Before Serializing Shared State
- Game thread, task graph, async and render threads. UObject access is game-thread only unless the API says otherwise.
- Cross async boundaries with `TWeakObjectPtr` (checked on use) or copied values, never raw `UObject*`.
- Give each piece of mutable state one writer: the owning component or subsystem.

### Make Operations Idempotent
Check these re-entry points:
- `BeginPlay` / `EndPlay`, `OnRegister` / `OnUnregister`
- PIE restart and level streaming in and out
- `OnRep_` functions, which the engine can call again when the property is set again
- save and load, and hot reload (Live Coding)

## Then Make it Right

### Fix Root Causes
- Reproduce it first. A null check that hides a crash is not a fix.
- Check the lifetime causes first: GC collection of a referenced `UObject` (use `UPROPERTY` to keep it alive), `TWeakObjectPtr` used after destruction, `EndPlay` ordering, PIE teardown.

### Test Behavior, Not Implementation
- Call the code the way gameplay calls it and check the result a player or system would see.
- Automation spec assertions must check a value. A test that passes when the function does nothing is discarded.

### Refactoring
- Pin the behavior with a test, change the structure, and show the test still passes with the same assertions.

## Practice

### Guard the Context Window
- Build and test logs are large. Summarise them with search for errors, warnings, `ensure`/`check` failures and crash callstacks. Never paste whole logs into the conversation.

### Worktree Cleanup (UE)
- Safe to delete when regenerated: `Intermediate/`, `Binaries/`, `DerivedDataCache/`, tool output folders such as `target/`, `.metrics/`. Check the project's VCS rules first: some projects track `Binaries/` for packaged builds.
- Never delete `Content/` or `.uasset`/`.umap` files, or `Saved/` config that the user has edited.
- Uncommitted work waits for a decision.

### Commit and Push (UE)
- A UE project may use Perforce, git, or git submodules for plugins. Check the project's VCS policy first.
- Never submit, push or merge without approval.
