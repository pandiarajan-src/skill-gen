# Build Error Analysis and Fixes

## Overview

Two projects failed to build: `ManagedWrapper` (C#) and `NativeCore` (C++). Each has distinct errors requiring targeted fixes.

---

## Project 1: ManagedWrapper (C#)

**File:** `C:\Repos\MyApp\ManagedWrapper\Interop.cs`

### Error 1 — CS0246: `NativeHandle` type not found (line 23)

**Root cause:** The type `NativeHandle` is either defined in an external assembly that is not referenced, or it lives in a namespace that is not imported via `using`.

**Fix:** Add the appropriate `using` directive at the top of `Interop.cs`. If `NativeHandle` is a custom type in another project/assembly, add a project or assembly reference in `ManagedWrapper.csproj`. Common example:

```csharp
using MyApp.NativeTypes; // or whichever namespace defines NativeHandle
```

If it is a third-party or sibling-project type, add the reference in the `.csproj`:

```xml
<ItemGroup>
  <ProjectReference Include="..\NativeTypes\NativeTypes.csproj" />
</ItemGroup>
```

---

### Error 2 — CS0103: `Marshal` does not exist (line 31)

**Root cause:** `Marshal` lives in `System.Runtime.InteropServices`, which is not imported.

**Fix:** Add the missing `using` directive at the top of `Interop.cs`:

```csharp
using System.Runtime.InteropServices;
```

---

### Error 3 — CS0029: Cannot implicitly convert `int` to `SafeHandle` (line 45)

**Root cause:** A raw `int` (likely a native handle value returned from P/Invoke) is being assigned directly to a `SafeHandle`-derived variable. `SafeHandle` is an abstract class; you cannot assign an `int` to it without explicit construction.

**Fix:** Wrap the integer in a concrete `SafeHandle` subclass. The most common choice for an interop scenario is `SafeFileHandle` (or a custom subclass). Replace the implicit assignment with an explicit construction:

```csharp
// Before (broken):
SafeHandle handle = someNativeFunction(); // returns int

// After (fixed) — using SafeFileHandle as an example:
SafeHandle handle = new SafeFileHandle((IntPtr)someNativeFunction(), ownsHandle: true);
```

If the project already defines a custom `SafeHandle` subclass, use its constructor instead. Also ensure `System.Runtime.InteropServices` is imported (covered by the fix for Error 2 above).

---

## Project 2: NativeCore (C++)

**File:** `C:\Repos\MyApp\NativeCore\src\NativeCore.cpp`

### Error — C4715: Not all control paths return a value in `NativeCore::Query` (line 88, treated as error)

**Root cause:** The `Query` method has at least one code path (e.g., the fall-through after an `if/else if` chain, or after a `switch` without a `default`) that does not execute a `return` statement. The project treats C4715 as an error (`/WX` or `/we4715` flag), so this halts the build.

**Fix:** Ensure every control path returns a value. The correct fix depends on the logic:

**Option A — Add a default return at the end of the function:**

```cpp
ResultType NativeCore::Query(/* params */)
{
    if (condition1)
    {
        // ...
        return result1;
    }
    else if (condition2)
    {
        // ...
        return result2;
    }

    // Explicitly handle the default case
    return ResultType{};  // or throw, or an appropriate sentinel value
}
```

**Option B — Add a `default` case to a `switch`:**

```cpp
switch (queryType)
{
    case TypeA: return handleA();
    case TypeB: return handleB();
    default:
        // return a safe default or throw
        return ResultType{};
}
```

Choose the option that correctly represents the intended behavior. If reaching the end of the function is a programming error, throwing or asserting is also valid:

```cpp
default:
    throw std::invalid_argument("Unhandled query type");
```

---

## Summary Table

| Project | File | Line | Error Code | Fix |
|---|---|---|---|---|
| ManagedWrapper | Interop.cs | 23 | CS0246 | Add `using` for the namespace defining `NativeHandle`, or add a project/assembly reference |
| ManagedWrapper | Interop.cs | 31 | CS0103 | Add `using System.Runtime.InteropServices;` |
| ManagedWrapper | Interop.cs | 45 | CS0029 | Construct a `SafeHandle` subclass (e.g., `new SafeFileHandle((IntPtr)value, true)`) instead of implicit int assignment |
| NativeCore | NativeCore.cpp | 88 | C4715 | Ensure all control paths in `NativeCore::Query` return a value; add a `default` return or `default` switch case |
