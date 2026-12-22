# Quality gates for Unreal Engine C++

**Status: build, test and crapper gates (1, 2, 3) work today; crapper measures C++ complexity and, for Unreal projects on Windows, coverage. dryer and mutator (gates 4, 5) do not support C++ yet.** Report each missing gate as "gate unavailable for C++" instead of running the tool. Do not pretend the gate passed.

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

```
crapper --test-filter <filter> <changed .cpp/.h files, or the module's Source dir>
crapper --no-coverage <same>        # complexity only, no editor run
```

Coverage (Unreal, Windows):
- crapper checks the build first. Every module that owns a scored file must be in its `Binaries/Win64/UnrealEditor.modules` with a DLL newer than the module's sources. Otherwise it stops with `build stale: rebuild first` and exit 3. Rebuild (section 1), then rerun. Never report that as 0%.
- It runs OpenCppCoverage around `UnrealEditor-Cmd` twice: once with no test (the startup baseline, cached per build in `<Project>/Saved/ubmode/`) and once with `<filter>`. Lines the editor runs while starting are left out. A function that only startup runs scores 0%, so read 0% on module-startup or registration code with that in mind.
- `<filter>` is the automation test prefix for the code you changed, as in section 2. Without `--test-filter` or `[tests] default_filter` crapper stops with exit 3 rather than run the whole suite.
- Results come from `index.json`. Failed tests are listed and their coverage still counts; report them as test failures (gate 2).
- Exit 3 with `C++ coverage could not be measured: ...` means the gate is unavailable for this run; say why, from that message. Settings: `[project]`, `[tests]`, `[coverage]` in `.ubmode/unreal.toml` (below).
- Cost: two editor boots on the first run after a build, one after that.

- Unreal macros are understood. A file under a `*.uproject`, `*.uplugin` or `*.Build.cs` gets the Unreal rules; generated files (`*.generated.h`, `*.gen.cpp`, `Intermediate/`), build output and `ThirdParty/` are skipped. Test files (`*Test(s).cpp`, `*.spec.cpp`, `Test/`, `*Tests` modules) are skipped unless named explicitly.
- Gate: every function you wrote or changed has CC below 10. CC is a floor for CRAP, so a function at CC 10 or more fails whatever its coverage. Split it.
- A line `C++ parse error inside <function> (line N)` on stderr means that function's CC may be wrong. Read line N. When a project macro causes it, propose a `[macros]` entry (below) to the project owner instead of ignoring the warning; otherwise read the function yourself and say so in the report.

- A line `scored <function> with the first branch of each #if` means the function did not parse with every `#if` branch in place, so crapper scored the first branch only (the `#else` for `#if 0`). Its CC leaves out decisions in the other branches; mention it when that function is part of the change.

### Project macros: `.ubmode/unreal.toml`

The engine's own macros are built in (`UCLASS`, `UPROPERTY`, `DECLARE_*`, `check`/`ensure`, `UE_LOG`, `TEXT`, `ON_SCOPE_EXIT`, ...). A project adds its own in the nearest `.ubmode/unreal.toml` above the source file, a project-owned file committed with the project:

```toml
[project]                      # all optional: found from the .uproject when absent
engine = "<engine root>"

[tests]
default_filter = "<automation test prefix>"   # --test-filter overrides it
nullrhi = true                 # false for tests that need rendering
timeout_seconds = 3600         # per editor run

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
- Coverage is not built for C++ yet. Without `--no-coverage`, C++ functions score 0% and crapper warns. Report coverage as "gate unavailable for C++". A project that already produces LCOV may pass it with `--coverage-command`.
- When coverage ships: OpenCppCoverage on a Development Editor build (section 1), CRAP threshold 10.

## 4. dryer — duplication — **planned, not built**

No C++ support yet. When it ships: default threshold 0.82 (review candidates from 0.8 upward), UE macro noise (UE_LOG, check/ensure, profiling macros) normalized, boilerplate such as `GetLifetimeReplicatedProps` ignored by default.

## 5. mutator — test thoroughness — **planned, not built**

No C++ support yet; when it ships it will need `--test-command` with the UE automation command from section 2 (there is no default C++ test command). Until then, judge test thoroughness by review: every branch of changed logic reached by an assertion.

## Several agents at once

The tools are safe to run from several agents at the same time, on different projects or one. Runs that execute a project's tests or edit its sources (coverage, mutation) take turns per project; a run that has to wait prints `Waiting for the test runs of <root>` and continues when the other finishes. Read-only runs (`--no-coverage`, dryer, mutator `--scan`) never wait. A first run that installs a tool's `.venv` makes the others wait for it. Do not delete a `target/.ubmode-tests.lock` file: the lock is an OS lock that its process releases on exit, the file itself is harmless.

## Log and report

Record every command, its exit code and the summary line of its output. Report failures with the relevant lines, never as "passed" without the output.
