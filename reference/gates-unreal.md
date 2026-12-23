# Quality gates for Unreal Engine C++

**Status: build, test, crapper and dryer gates (1–4) work today; crapper measures C++ complexity and, for Unreal projects on Windows, coverage. mutator (gate 5) scans C++ mutation sites and has an opt-in Win64 execution preview for disposable workspaces.** Report an unavailable part as "gate unavailable" instead of pretending it passed.

Commands use placeholders. Fill them from the project's own instructions. Never hard-code a project name, module or path.

## 1. Build (first gate)

```
<EngineRoot>\Engine\Build\BatchFiles\Build.bat <Target> Win64 <Configuration> -Project=<ProjectRoot>\<Name>.uproject -WaitMutex -NoHotReloadFromIDE
```

- `<EngineRoot>` comes from the `.uproject`'s engine association (registry `HKCU\Software\Epic Games\Unreal Engine\Builds`, or the project's own instructions).
- Live Coding does not count as the build: it can hide header and reflection changes.
- Development Editor is fine for coverage at function level. Use Debug or DebugGame only when you need exact line-level hits. Optimized code inlines, which can blur individual lines. Say which configuration you used.
- Measure only against a fresh build. A module that exists in source but has no DLL makes the editor quit at startup with no report. That result means "build stale", not "0% coverage".
- A build failure is the first result to report. Do not run tests on a failed build.

## 2. Tests

```
<EngineRoot>\Engine\Binaries\Win64\UnrealEditor-Cmd.exe <ProjectRoot>\<Name>.uproject -ExecCmds="Automation RunTests <filter>;Quit" -TestExit="Automation Test Queue Empty" -unattended -nosplash -nosound -NoP4 -ReportExportPath=<report dir> -abslog=<log path>
```

- Read the result from `index.json` in the report directory, not from stdout. Stdout is large.
- `-nullrhi` speeds up logic-only tests but breaks or skips tests that create RHI, rendering or Slate resources. State which mode was used; run render-dependent tests without it.
- `<filter>` is a test name prefix from the project's test module. Where tests live is a project decision — read it from the project's instructions.
- One filter at a time. A full `""` filter runs the whole suite and can take hours.

## 3. crapper — complexity and coverage

For the CRAP gate, run this from the Unreal project root after a fresh editor build:

```
crapper --test-filter <automation test prefix> <changed C++ files or module Source dir>
```

- **Do not pass `--no-coverage` for this gate.** That flag explicitly skips the editor and OpenCppCoverage. It reports complexity only, with coverage and CRAP marked `N/A`. Report it as **not measured**, not as unavailable or 0%.
- To report why coverage is unavailable, attempt the measurement first and quote the actual error. Do not infer a missing tool from a complexity-only run. Confirm a fresh measurement from the automation results and coverage values, not the presence of a tool on PATH or a prior snapshot.

Coverage (Unreal, Windows):
- crapper checks the build first. Every module that owns a scored file must be in its `Binaries/Win64/UnrealEditor.modules` with a DLL newer than the module's sources. Otherwise it stops with `build stale: rebuild first` and exit 3. Rebuild (section 1), then rerun. Never report that as 0%.
- It runs OpenCppCoverage around `UnrealEditor-Cmd` twice: once with no test (the startup baseline, cached per build in `<Project>/Saved/ubmode/`) and once with `<filter>`. Lines the editor runs while starting are left out. A function that only startup runs scores 0%, so read 0% on module-startup or registration code with that in mind.
- Use an explicit `--test-filter`, a matching `[tests.map]` entry, or `[tests] default_filter`, in that order. Without a filter crapper stops with exit 3 rather than run the whole suite. If selected files resolve to different filters, run the groups separately or give an explicit filter that covers them all.
- Results come from `index.json`. Failed tests are listed and their coverage still counts; report them as test failures (gate 2).
- Exit 3 with `C++ coverage could not be measured: ...` means the gate is unavailable for this run; say why, from that message. Settings: `[project]`, `[tests]`, `[coverage]` in `.ubmode/unreal.toml` (below).
- Cost: two editor boots on the first run after a build, one after that.

- Unreal macros are understood. A file under a `*.uproject`, `*.uplugin` or `*.Build.cs` gets the Unreal rules; generated files (`*.generated.h`, `*.gen.cpp`, `Intermediate/`), build output and `ThirdParty/` are skipped. Test files (`*Test(s).cpp`, `*.spec.cpp`, `Test/`, `*Tests` modules) are skipped unless named explicitly.
- Gate: every function you wrote or changed has CC below 10. CC is a floor for CRAP, so a function at CC 10 or more fails whatever its coverage. Split it.
- A line `C++ parse error inside <function> (line N)` on stderr means that function's CC may be wrong. Read line N. When a project macro causes it, propose a `[macros]` entry (below) to the project owner instead of ignoring the warning; otherwise read the function yourself and say so in the report.

- A line `scored <function> with the first branch of each #if` means the function did not parse with every `#if` branch in place, so crapper scored the first branch only (the `#else` for `#if 0`). Its CC leaves out decisions in the other branches; mention it when that function is part of the change.

### Project settings: `.ubmode/unreal.toml`

The nearest `.ubmode/unreal.toml` above a source file holds project-owned settings: test filters, coverage tooling, and custom macros. The engine's own macros are built in (`UCLASS`, `UPROPERTY`, `DECLARE_*`, `check`/`ensure`, `UE_LOG`, `TEXT`, `ON_SCOPE_EXIT`, ...).

```toml
[project]                      # all optional: found from the .uproject when absent
engine = "<engine root>"

[tests]
default_filter = "<automation test prefix>"   # optional fallback
nullrhi = true                 # false for tests that need rendering
timeout_seconds = 3600         # per editor run

[tests.map]
"Source/**/Inventory*.cpp" = "Project.Inventory"
"Source/Runtime/Private/InventoryRules.cpp" = "Project.Inventory.Rules"

[coverage]
opencppcoverage = "<path to OpenCppCoverage.exe>"

[macros]
erase = ["MY_DIAG_PREFIX"]     # blank NAME, and NAME(...) when written as a call
stub  = ["MY_DECLARE_THING"]   # NAME(...) becomes an empty declaration `;`
keep  = ["SOME_NAME"]          # never rewrite NAME, which switches a built-in rule off

[macros.rewrite]               # replace the name alone with C++ that parses
MY_SCOPE_GUARD = "[&]()"       # MY_SCOPE_GUARD { ... }; becomes a lambda statement
```

- Which to use: a prefix or decoration that adds nothing to control flow → `erase`. A declaration macro (declares a type, a delegate, a log category) → `stub`. A macro that opens a block or stands for a construct → `rewrite` with the smallest C++ that has the same shape. Its decisions then count toward the enclosing function.
- A rewrite must be no longer, in UTF-8 bytes, than the macro name, so line numbers stay exact. `[&]()` (5 bytes) fits nearly any name; `auto _=[&]()` needs 12.
- A project's names take precedence over the built-in patterns. Every mistake in the file (unknown key, bad name, rewrite too long, one name in two lists) stops the run with the file and key named.
- `[tests.map]` paths are relative to the directory containing `.ubmode/`. Use case-sensitive paths with `/`; `*` and `?` stay within a component, and `**` matches zero or more directories. Exact paths beat globs; applicable globs that name different tests are an error. The nearest config applies without merging with its parents.
- An agent can propose entries by finding tests and checking the baseline and coverage for the associated source. The project owner reviews and commits its mapping. When a test is added, renamed, moved, or stops covering a mapped file, revisit the affected entries rather than remapping the whole project.

## 4. dryer — duplication

```
dryer --changed                     # the files you added or edited (git or Perforce)
dryer -s Source -s Plugins          # a whole project; seconds, not minutes
```

- `--changed` (all three tools) uses the closest `.git` or Perforce config at or above `--root`. Under Git it also lists the edits inside nested repositories and submodules, such as a plugin with its own `.git`, except under skipped directories (`ThirdParty/`, build output). Exit 4 means no scan ran because no eligible file was selected; it is never a pass. If only tests changed, rerun with `--include-tests`; if selection is uncertain, pass the files explicitly without `--changed`.
- Default threshold 0.82. Review every candidate in the files you changed; a pair outside them is context, not a task.
- Function bodies are compared. Logging, assert and profiling macros written as statements are left out, `LOCTEXT` is a literal, and boilerplate overrides (`GetLifetimeReplicatedProps`, `StartupModule`, `ShutdownModule`, `PostEditChangeProperty`, `IsDataValid`, `GetPrimaryAssetId`) are not compared.
- A deliberate copy is marked `// dryer:ignore` on the line above the function. A name every class in the project repeats goes under `[dryer] ignore_functions` in `.ubmode/unreal.toml`; that is a project decision, so propose it instead of adding it.
- Test files are skipped; `--include-tests` compares them too.
- A stderr line `C++ parse error inside F` means F may hide a duplicate; fix it the same way as for crapper (section 3).
- A large cluster (many functions that differ only in literals, such as rows of settings written as constructors) is one finding: name the cluster and its size, do not list its pairs.
- `dryer --members` also compares the UPROPERTY bundles of UCLASS/USTRUCT bodies as their own kind of candidate. Use it when reviewing config structs: two classes carrying the same bundle are a candidate for one shared USTRUCT. It is opt-in because most reviews do not need it.

## 5. mutator — test thoroughness — **opt-in C++ execution preview**

```
mutator --scan --no-coverage -s Source    # lists mutation sites per file
```

- `--scan` works for C++ today: it lists every site (`==`/`!=`, boundary comparisons, arithmetic, `&&`/`||`, deleted `!` and unary `-`, `true`/`false`, `0`/`1`, and every `if`/`while`/`for`/`do` condition wrapped in `!()`). Excluded, as uncompilable or not runtime behavior: preprocessor lines, `constexpr`/`consteval`/`static_assert`, template arguments, array sizes, enum and `case` values, default arguments, and the arguments of `check`/`ensure`/`verify`/logging macros. Sites inside rewritten macros are dropped.
- For execution, use an explicitly approved writable, disposable project workspace and an installed Win64 x64 shared Development Editor target. Do not opt in on a live checkout. With other editors closed, select one implementation file and at most 16 sites using `mutator --unreal-target <EditorTarget> --lines <Line,...> <File>`. If no file mapping or default applies, add `--test-filter <Filter>`; an explicit filter always overrides the config. The same filter drives coverage, the original baseline and each fresh-editor trial. The schema experiment is not a gate. Results from older runs are not reused.
- Count only completed trials from the selected build and test set. List compiler exclusions separately as unverified. A failed baseline, invalid build, crash, timeout or incomplete trial blocks the run; do not report an earlier snapshot as current. The tool restores the originals and rebuilds clean editor binaries before writing metrics. If `target/ubmut-pending.json` remains, stop and follow the tool README's recovery steps before using that workspace.
- For costs, read `target/ubmut-*/timings.json` from the reported run directory. Keep mutant build time separate from coverage, editor trials, baseline, and clean rebuild. Compare `phase_seconds.mutant_build` across similar runs before recommending schema acceleration; it cannot save editor time just by reusing the binary.
- Without an approved disposable workspace, report the execution gate as unavailable. Use the scan's site list to review whether every branch of changed logic is reached by an assertion.

## Several agents at once

The tools are safe to run from several agents at the same time, on different projects or one. Runs that execute a project's tests or edit its sources (coverage, mutation) take turns per project; a run that has to wait prints `Waiting for the test runs of <root>` and continues when the other finishes. Read-only runs (`--no-coverage`, dryer, mutator `--scan`) never wait. A first run that installs a tool's `.venv` makes the others wait for it. Do not delete a `target/.ubmode-tests.lock` file: the lock is an OS lock that its process releases on exit, the file itself is harmless.

## Log and report

Record every command, its exit code and the summary line of its output. Report failures with the relevant lines, never as "passed" without the output.
