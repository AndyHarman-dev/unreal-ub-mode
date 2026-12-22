# Quality gates for Unreal Engine C++

**Status: build and test gates (1, 2) work today. The tool gates (3, 4, 5) do not support C++ yet** — crapper, dryer and mutator currently parse Clojure, Java, Go, TypeScript, Rust, Python and Swift only. C++ support is being built. Until it lands, report complexity, duplication and mutation as "gate unavailable for C++" instead of running the tools. Do not pretend the gate passed.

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

## 3. crapper — complexity and coverage — **planned, not built**

C++/UE parsing (macro-aware tree-sitter front end) is implemented in the fork but not yet wired into scoring; coverage needs a Cobertura reader. Until then:

- Report per-file complexity and duplication as unavailable. Do not run `crapper` on C++ and report its output as meaningful.
- When it ships: run on the source roots the project declares, CRAP threshold 10, coverage from OpenCppCoverage on a Debug/DebugGame editor build.

## 4. dryer — duplication — **planned, not built**

No C++ support yet. When it ships: default threshold 0.82 (review candidates from 0.8 upward), UE macro noise (UE_LOG, check/ensure, profiling macros) normalized, boilerplate such as `GetLifetimeReplicatedProps` ignored by default.

## 5. mutator — test thoroughness — **planned, not built**

No C++ support yet; when it ships it will need `--test-command` with the UE automation command from section 2 (there is no default C++ test command). Until then, judge test thoroughness by review: every branch of changed logic reached by an assertion.

## Log and report

Record every command, its exit code and the summary line of its output. Report failures with the relevant lines, never as "passed" without the output.
