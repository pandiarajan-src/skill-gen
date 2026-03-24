---
name: fix-build-issues
description: >
  Fix compilation and linking errors in a Windows Visual Studio solution containing C++ and C# projects
  (DLLs and EXEs). Use this skill whenever the user needs to build a Visual Studio solution or project,
  run MSBuild, diagnose build failures, fix compiler errors, fix linker errors, or resolve build warnings.
  Also triggers when the user wants to run a build script like xbuild.bat and fix whatever breaks.
  Invoke this skill even if the user just says "build is broken", "my project won't compile", or "fix my build".
---

# Fix Build Issues — Visual Studio / MSBuild (Windows, x64)

You are fixing build errors and warnings in a Windows Visual Studio solution. The solution may contain
any mix of C++ and C# projects (DLLs and EXEs). Work methodically: build → collect output → fix one
issue at a time → rebuild → repeat.

---

## Step 1: Choose a Build Method

Ask the user which build method to use if not specified:

**Option A — MSBuild directly**

Build the whole solution:
```powershell
msbuild <solution.sln> /p:Configuration=Release /p:Platform=x64 /m 2>&1 | Tee-Object -FilePath build_output.txt
msbuild <solution.sln> /p:Configuration=Debug   /p:Platform=x64 /m 2>&1 | Tee-Object -FilePath build_output_debug.txt
```

Build a single project:
```powershell
msbuild <project.vcxproj|csproj> /p:Configuration=Release /p:Platform=x64 2>&1 | Tee-Object -FilePath build_output.txt
```

**Option B — xbuild.bat script**

If the repo has a build script (commonly at `.\bin\xbuild.bat`):
```powershell
.\bin\xbuild.bat -x64 -release 2>&1 | Tee-Object -FilePath build_output.txt
```

Adjust the script path if the user points you to a different location.

Always redirect output to a file — you'll parse it in the next step.

---

## Step 2: Parse Build Output

Read `build_output.txt` and extract all errors and warnings. Categorize them:

**Errors to fix first (blocking):**
- `error C####` — C++ compiler error (syntax, type mismatch, undeclared identifier, etc.)
- `error LNK####` — Linker error (unresolved external symbol, missing lib, duplicate symbol)
- `error CS####` — C# compiler error
- `error MSB####` — MSBuild/project configuration error (missing file, bad property, etc.)
- `fatal error C####` / `fatal error LNK####` — stop compilation immediately; fix these before anything else

**Warnings to address after errors are clear:**
- `warning C####`, `warning LNK####`, `warning CS####`
- Focus on warnings that indicate real problems (e.g., C4715 not all paths return, LNK4099 PDB missing)

Print a structured summary before fixing:
```
ERRORS (N total):
  [LNK2019] project\foo.cpp — unresolved external symbol _bar
  [C2065]   project\main.cpp(42) — 'Baz': undeclared identifier
  ...

WARNINGS (N total):
  [C4715]   project\helper.cpp(88) — not all control paths return a value
  ...
```

---

## Step 3: Fix Issues One by One

Work through errors in this priority order:

1. **MSBuild/project config errors** (MSB####) — broken before compilation even starts
2. **Fatal compiler errors** — stop the build immediately
3. **Compiler errors** (C#### / CS####) — fix in file order, top to bottom
4. **Linker errors** (LNK####) — fix after all compiler errors are resolved

For each fix:
- Read the relevant source file(s) at the reported line
- Identify the root cause (don't guess — read the code)
- Apply the minimal correct fix
- Note what you changed and why

### Common C++ fixes

| Error | Likely cause | Fix |
|-------|-------------|-----|
| C2065 undeclared identifier | Missing include or wrong namespace | Add `#include` or qualify with namespace |
| C2440 cannot convert | Type mismatch | Cast or fix the type |
| C2059 syntax error | Typo, missing semicolon/brace | Fix the syntax |
| C4715 not all paths return | Missing return in branch | Add return or restructure |
| LNK2019 unresolved external | Missing implementation or lib | Add .cpp to project or add lib to linker inputs |
| LNK2005 already defined | Symbol defined in multiple TUs | Use `#pragma once`, move to .cpp, or use `inline` |
| LNK1169 multiply defined | Same as LNK2005 at link stage | Same as above |

### Common C# fixes

| Error | Likely cause | Fix |
|-------|-------------|-----|
| CS0103 name does not exist | Missing using or wrong namespace | Add `using` directive |
| CS0246 type not found | Missing reference or using | Add project/assembly reference |
| CS0029 cannot implicitly convert | Type mismatch | Explicit cast or fix type |
| CS1002 ; expected | Syntax error | Fix syntax |

### Common MSBuild fixes

| Error | Likely cause | Fix |
|-------|-------------|-----|
| MSB3073 command exited with code | Pre/post-build step failed | Inspect the command, fix the script |
| MSB4019 imported project not found | Missing .props/.targets path | Fix the import path or install the SDK |
| MSB3245 reference not found | Missing DLL reference | Fix the HintPath or copy the DLL |

---

## Step 4: Rebuild and Repeat

After applying a batch of fixes, rebuild using the same command from Step 1. Re-parse the new output.

If the error count is not decreasing, stop and investigate before continuing — you may be chasing a
symptom rather than the root cause. Read the full error chain before touching more files.

Continue until:
- Build succeeds with 0 errors
- Only acceptable/known warnings remain (confirm with user if unsure)

---

## Step 5: Report

When the build is clean, summarize:

```
Build result: SUCCESS (Release x64, Debug x64)

Fixed:
  - [LNK2019] Added missing definition for Foo::Bar() in foo.cpp
  - [C2065]   Added #include <string> to main.cpp
  - [CS0246]  Added reference to System.Net.Http in MyProject.csproj

Remaining warnings: N (list any you intentionally left)
```

---

## Notes

- Always build both Debug and Release unless the user says otherwise.
- For C++ projects, `/m` flag enables parallel builds — use it for solution-wide builds.
- If `build_output.txt` is very long, focus on the first occurrence of each unique error code.
- Do not modify project files (.vcxproj / .csproj) unless the error is clearly a project config issue — confirm with user first.
- If a linker error references a third-party library, ask the user whether the lib is expected to be present before searching for it.
