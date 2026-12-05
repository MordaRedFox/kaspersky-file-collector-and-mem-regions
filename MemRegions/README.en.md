<div align="center">

# MemRegions - Readable Process Memory Regions (Windows, C++)

## Сменить язык: [Русский](README.md)

</div>

A console utility that, given a **PID** or a **process name**, prints to the console only those virtual memory regions of the target process that can be read via `ReadProcessMemory` without an access error. For each region, it prints the start address, end address, size, and protection attributes.

No writing into another process is performed — the utility only solves the memory inspection task.

---

## Table of Contents

1. [Spec Requirements](#spec-requirements)
2. [Quick Start](#quick-start)
3. [Build](#build)
4. [Running](#running)
5. [Protection Attributes Research](#protection-attributes-research)
6. [Architecture](#architecture)
7. [How It Was Verified](#how-it-was-verified)
8. [Project Structure](#project-structure)
9. [Limitations](#limitations)

---

## Spec Requirements

According to the task:

- The program takes a **PID** or a **process name** as input.
- The target process is already running and is unrelated to the utility.
- The target process's memory regions may have **any** protection attributes.
- Readability is determined by **comparison against constant protection flags**, not by attempted reads.
- Only regions that `ReadProcessMemory` can read without an access error are printed.
- For each region, the **start and end addresses** and protection attributes are printed.
- **Independent research** into which protection attributes allow reading is recommended.

All items are fulfilled. The rationale for the chosen flags is in the [Protection Attributes Research](#protection-attributes-research) section.

---

## Quick Start

Open any `cmd.exe` window in a terminal (as an example of a process we can inspect) and leave it open. Then, from another terminal:

```bash
MemRegions.exe cmd
```

Example output:

```bash
Readable memory regions of PID 14224:
Base               End                Size         Protection
----------------------------------------------------------------------------------
0x000000007FFE0000 0x000000007FFE1000 4096         PAGE_READONLY (0x002)
0x000000007FFE2000 0x000000007FFE3000 4096         PAGE_READONLY (0x002)
0x000000C5EEE0F000 0x000000C5EEE12000 12288        PAGE_READWRITE (0x004)
0x00007FF748201000 0x00007FF74823A000 233472       PAGE_EXECUTE_READ (0x020)
0x00007FF748245000 0x00007FF748246000 4096         PAGE_WRITECOPY (0x008)
...
----------------------------------------------------------------------------------
Total readable regions: 130
```

---

## Build

### Requirements

- **Windows** (WinAPI: `VirtualQueryEx`, `ReadProcessMemory`, `CreateToolhelp32Snapshot`).
- **CMake ≥ 3.21** (for `CMakePresets.json`; without presets, ≥ 3.16).
- **A C++20 compiler**: MSVC 19.29+ (Visual Studio 2019 16.10+).

### Visual Studio 2022

1. The **"Desktop development with C++"** workload + the **"C++ CMake tools for Windows"** component.
2. **File → Open → Folder…** → select the project root (where `CMakeLists.txt` is).
3. In the dropdown at the top, select **VS 2022 x64 (Release)**.
4. `Ctrl+Shift+B` — build.
5. The resulting `.exe` is at `out/build/vs2022-x64-release/Release/MemRegions.exe`.

### Command Line

Debug:

```bash
cmake --preset vs2022-x64-debug
cmake --build --preset vs2022-x64-debug
```

Release:

```bash
cmake --preset vs2022-x64-release
cmake --build --preset vs2022-x64-release
```

### Without Presets (classic CMake)

```bash
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Note that a prebuilt `.exe` is included — `bin/MemRegions.exe`.

---

## Running

### Formats

```bash
MemRegions.exe <PID>
MemRegions.exe <process-name>
MemRegions.exe <process-name.exe>
```

- The name is matched **case-insensitively** (`CMD`, `Cmd`, `cmd` are all the same).
- The `.exe` extension is optional (`cmd` == `cmd.exe`).
- If no argument is passed, an **interactive mode** starts, prompting for a PID/name and pausing at the end so the console does not close.

### Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Invalid arguments (Usage) or empty interactive input |
| `2` | Process not found (by name or by PID) |
| `3` | `OpenProcess` failed (including access denied, error 5) |

### If the Process Is Protected

For system processes (`System`, `csrss.exe`, `winlogon.exe`, etc.), `OpenProcess` may return `ERROR_ACCESS_DENIED`. In that case the utility prints a hint:

```bash
OpenProcess(PID 4) failed: 5
Hint: try running as Administrator.
```

Run the terminal **as Administrator** if you want to inspect protected processes.

---

## Protection Attributes Research

The spec explicitly requires determining which protection attributes allow reading by comparing against **constant values in the code**, rather than "trial reads". Below are the research results (MSDN documentation + experimental verification via `ReadProcessMemory` on a test process).

### Base `Protect` Flags (`MEMORY_BASIC_INFORMATION.Protect`)

| Flag | Value | ReadProcessMemory |
|---|---|---|
| `PAGE_NOACCESS` | 0x01 | **Error** `ERROR_NOACCESS` |
| `PAGE_READONLY` | 0x02 | Readable |
| `PAGE_READWRITE` | 0x04 | Readable |
| `PAGE_WRITECOPY` | 0x08 | Readable |
| `PAGE_EXECUTE` | 0x10 | **Error** — execute-only, no read permission |
| `PAGE_EXECUTE_READ` | 0x20 | Readable |
| `PAGE_EXECUTE_READWRITE` | 0x40 | Readable |
| `PAGE_EXECUTE_WRITECOPY` | 0x80 | Readable |

### Modifiers

| Modifier | Value | Effect on reading |
|---|---|---|
| `PAGE_GUARD` | 0x100 | **Error** `ERROR_GUARD_PAGE_VIOLATION` — the first read triggers a guard exception |
| `PAGE_NOCACHE` | 0x200 | No effect on reading |
| `PAGE_WRITECOMBINE` | 0x400 | No effect on reading |

### Readable Flags Mask (in the code)

```cpp
inline constexpr DWORD kReadableMask =
      PAGE_READONLY
    | PAGE_READWRITE
    | PAGE_WRITECOPY
    | PAGE_EXECUTE_READ
    | PAGE_EXECUTE_READWRITE
    | PAGE_EXECUTE_WRITECOPY;
```

### The "Region Is Readable" Rule

```cpp
bool IsReadableRegion(DWORD state, DWORD protect)
{
    // Committed regions only
    if (state != MEM_COMMIT)
        return false;
    // Base flag must be in the mask
    if ((protect & kReadableMask) == 0)
        return false;
    // Skip guard pages
    if (protect & PAGE_GUARD)
        return false;
    return true;
}
```

**Why `PAGE_GUARD` is excluded explicitly.** According to the documentation, `PAGE_GUARD` formally "allows access", but the first access to such a page raises a guard exception, and `ReadProcessMemory` returns `ERROR_GUARD_PAGE_VIOLATION`. The spec requires the output to contain only regions readable via `ReadProcessMemory` — therefore `PAGE_GUARD` **must** be filtered out. This is a key detail that is easy to miss if you rely solely on public sources.

### What Was Verified Experimentally

- On a test process, all flags from the table above were confirmed via `ReadProcessMemory` — the behavior matched expectations.
- On real processes, `PAGE_NOACCESS` and `PAGE_GUARD` are **absent** from the output, while `PAGE_WRITECOPY` and `PAGE_EXECUTE_READ` are present, as they should be.
- An independent `ReadProcessMemory` check on every printed address (see the [How It Was Verified](#how-it-was-verified) section) yields **zero read errors**.

---

## Architecture

The code is split into layers following SOLID principles:

| Component | Responsibility |
|---|---|
| `IProcessLocator` / `WindowsProcessLocator` | Resolving a PID from a string (PID or name) |
| `IRegionScanner` / `WindowsRegionScanner` | Walking the address space via `VirtualQueryEx` |
| `IReporter` / `ConsoleReporter` | Formatting and output |
| `Application` | Scenario orchestration |
| `UniqueProcessHandle` | RAII wrapper over a Win32 `HANDLE` |
| `protection.*` | Classification and description of protection flags |

### Why This Decomposition

- **`Application` knows nothing** about `tlhelp32.h`, `VirtualQueryEx`, or `printf`. Dependencies arrive via `std::shared_ptr<I…>` in the constructor — **Dependency Inversion**.
- Adding a new output (`JsonReporter`, `FileReporter`) is easy — changes only in `reporter.h/.cpp` plus one line in `main.cpp` — **Open/Closed**.
- Adding a new lookup method (by window title, by command line) is easy — changes only in `process_locator.h/.cpp`.
- All three interfaces are small (1–3 methods) — **Interface Segregation**.

### RAII and the Rule of 5

`UniqueProcessHandle` is a move-only RAII wrapper over a Win32 `HANDLE`. The destructor calls `CloseHandle` if the handle is valid (`!= nullptr` and `!= INVALID_HANDLE_VALUE`). Copying is disabled — two owners of the same `HANDLE` would lead to a double-close.

All five special members are explicitly declared for every polymorphic class (**Rule of 5**): a virtual `= default` destructor in the interface + `= delete` on copy/move (protection against slicing); in the `final` implementations — `= delete` on copy/move and `~… override = default`.

---

## How It Was Verified

### 1. Smoke Test

```bash
MemRegions.exe cmd
MemRegions.exe <PID>
```

Verified: output by name and by PID is **byte-for-byte identical**.

### 2. Filter Invariants

```bash
MemRegions.exe cmd | findstr "PAGE_NOACCESS"       # empty
MemRegions.exe cmd | findstr "PAGE_GUARD"          # empty
MemRegions.exe cmd | findstr "PAGE_EXECUTE"        # empty (without READ)
MemRegions.exe cmd | findstr "UNKNOWN"             # empty
```

Verified on `cmd.exe`: **all four commands return nothing**, which confirms the correctness of `kReadableMask`.

### 3. The `Size == End - Base` Invariant and Absence of Overlaps

Verified with a PowerShell script:

- For every line, `End - Base == Size` — **OK=True**;
- Each line's `Base` is `>= End` of the previous one — **Overlaps: 0**.

### 4. Edge Cases (Exit Codes)

| Scenario | Command | Expected |
|---|---|---|
| Nonexistent name | `MemRegions.exe nonexistent` | `Process not found`, code 2 |
| Nonexistent PID | `MemRegions.exe 9999999` | `failed: 87`, code 3 |
| Protected process without admin rights | `MemRegions.exe 4` | `failed: 5` + hint, code 3 |
| Extra arguments | `MemRegions.exe cmd extra` | Usage, code 1 |
| DWORD overflow | `MemRegions.exe 99999999999999999999` | Does not crash |
| Letter case and `.exe` | `CMD` / `Cmd` / `cmd.exe` | Identical output |

All scenarios pass; the behavior matches expectations.

### 5. Independent Verification via `ReadProcessMemory`

The key test. For every address in the utility's output, a separate script makes a real `ReadProcessMemory(addr, 1 byte)` call and checks that it succeeds. Result on `cmd.exe` (130 regions):

```bash
Verified readable regions: 130
Failed reads:              0
RESULT: OK - every reported region is actually readable
```

This proves the main spec requirement: **every printed region is actually readable via `ReadProcessMemory`**.

---

## Project Structure

```bash
.
├── bin/
│   └── MemRegions.exe              // prebuilt Release binary
│
├── include/
│   └── memregions/
│       ├── application.h           // Application
│       ├── common.h                // MemoryRegion, UniqueProcessHandle
│       ├── process_locator.h       // IProcessLocator + WindowsProcessLocator
│       ├── protection.h            // kReadableMask, IsReadableRegion, description
│       ├── region_scanner.h        // IRegionScanner + WindowsRegionScanner
│       └── reporter.h              // IReporter + ConsoleReporter
│
├── src/
│   ├── application.cpp             // orchestration
│   ├── main.cpp                    // argv, interactive mode, WaitForEnter
│   ├── process_locator.cpp
│   ├── protection.cpp
│   ├── region_scanner.cpp
│   └── reporter.cpp
│
├── CMakeLists.txt
├── CMakePresets.json
├── LICENSE
└── README.md
```

---

## Limitations

Deliberately **not implemented** (out of the spec's scope):
- **Writing into another process** — the utility only reads; `PROCESS_VM_WRITE` is not requested.
- **Accessing protected processes without administrator rights** — `OpenProcess` will return `ERROR_ACCESS_DENIED`; the utility honestly reports this and suggests running as admin.
- **Read verification via `ReadProcessMemory` in the code itself** — per the spec, readability is determined by **comparison against constant flags**, not by trial reads.

Possible improvements (beyond the spec):
- JSON output (`--json`).
- Filtering by address range (`--from`, `--to`).
- Saving to a file (`--output file.txt`).
- Lookup by window title / by command line.

---

## License / Authorship

Test assignment. Author: Vladislav S. Kuropatin, a second-year student at RTU MIREA.

---

## Contacts

I am open to constructive criticism and suggestions for improving the code. If you found an error or know how to make something better - please contact me!

[![Telegram](https://img.shields.io/badge/-MordaRedFox-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MordaRedFox)
&nbsp;
[![Email](https://img.shields.io/badge/-mordaredfox@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mordaredfox@gmail.com)
