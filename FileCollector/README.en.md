<div align="center">

# FileCollector

## Сменить язык: [Русский](README.md)

</div>

A thread-safe `FileCollector` class that assembles a file from chunks arriving over the "network" in arbitrary order. Chunks may overlap, be duplicated, and arrive with gaps. A single file can be assembled by multiple threads concurrently; different files are synchronized independently and do not interfere with each other.

Networking is not implemented - the task is about the collector itself.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Project Structure](#project-structure)
3. [Solution Overview](#solution-overview)
4. [Public API](#public-api)
5. [Thread Safety](#thread-safety)
6. [Performance and Complexity](#performance-and-complexity)
7. [Edge Cases](#edge-cases)
8. [Tests](#tests)
9. [Build](#build)
10. [Limitations and Possible Improvements](#limitations-and-possible-improvements)

---

## Quick Start

Minimal example: assemble a file from three overlapping chunks (the example taken straight from the spec).

```cpp
#include "file_collector.h"
#include <cstdio>

int main() {
    safe_board::FileCollector c;
    // A 10-byte file.
    c.CollectFile(/*fileId=*/1, /*fileSize=*/10);
    // Chunk #1: [A, B, C, D] starting at 0.
    c.OnNewChunk(1, 0, {'A', 'B', 'C', 'D'});
    // Chunk #2: [C, D, E, F] starting at 2 - overlaps the previous one.
    c.OnNewChunk(1, 2, {'C', 'D', 'E', 'F'});
    // Chunk #3: [G, H, I, J] starting at 6 - no overlap.
    c.OnNewChunk(1, 6, {'G', 'H', 'I', 'J'});
    // Snapshot of the current state.
    if (auto snap{ c.GetFile(1) }; snap && snap->IsComplete())
    {
        if (auto bytes{ snap->Materialize()})
        {
            std::fwrite(bytes->data(), 1, bytes->size(), stdout);
            std::fputc('\n', stdout);
        }
    }
    // Expected output: ABCDEFGHIJ
    return 0;
}
```

If the file is not yet complete, `Materialize()` returns `std::nullopt`. To process partially received data, use `ForEachChunk()` - it hands out `std::span`s over the already assembled intervals without copying.

---

## Project Structure

```bash
.
├── include/
│   └── file_collector.h         // public API (FileCollector, FileSnapshot)
│
├── src/
│   └── file_collector.cpp       // implementation
│
├── tests/
│   └── file_collector_test.cpp  // GoogleTest-based tests
│
├── CMakeLists.txt
├── CMakePresets.json
├── LICENSE
└── README.md
```

---

## Solution Overview

### Chunk Storage

For each file - a `std::map<size_t, std::shared_ptr<const std::vector<uint8_t>>>`:
- **Key** - the start of a contiguous data interval;
- **Value** - an immutable buffer.

The invariant is maintained: **intervals neither overlap nor touch**. Every insertion merges the new range with 0..N neighbors that overlap or adjoin it (checked via `prev_end >= pos` on the left and `next_start <= newEnd` on the right).

What this gives us:
- **Overlapping chunks** are merged; redundant bytes are not duplicated;
- **Duplicates** are idempotent - the `collectedBytes` counter does not grow;
- **Gaps** are stored naturally: there is simply a "hole" in positions between intervals, and the map handles this without allocating memory for the missing bytes;
- **Reconstruction** of the file is a single linear pass over the map.

Why `std::map` instead of, say, a sparse array / bitmap:
- The file size is not known upfront (it is set in `CollectFile`, but is not capped);
- There may be few chunks and they may be large - the map does not allocate memory for bytes that "have not arrived yet";
- Merging neighbors in a map is O(log n + k), where k is the number of affected intervals.

Why `std::shared_ptr<const std::vector<uint8_t>>` instead of `std::vector`:
- Once inserted, chunk data is **immutable** - this lets a snapshot share it **without copying**;
- `FileSnapshot` holds a shared `map<...>` rather than a copy of the payload - taking a snapshot is O(n) in the number of intervals, not in the file size.

### File Retrieval

The `GetFile(fileId)` method returns `std::optional<FileSnapshot>` rather than `std::vector<uint8_t>`. Returning a vector directly does not meet the spec requirements:

| Spec requirement | Direct `vector` | `FileSnapshot` |
|---|---|---|
| Partial retrieval | ✗ (all or nothing) | ✓ `ForEachChunk` |
| Full retrieval | ✓ | ✓ `Materialize` |
| Minimal copying | ✗ (a copy of all data) | ✓ (snapshot is O(number of intervals), payload is shared) |
| Thread safety | ✗ (mutable vector) | ✓ (immutable snapshot) |
| Awareness of incompleteness | ✗ | ✓ `IsComplete()`, `CollectedBytes()` |

`FileSnapshot` is immutable after creation - it can be passed between threads without locks.

---

## Public API

### `class FileCollector`

```cpp
class FileCollector {
public:
    FileCollector() = default;
    FileCollector(const FileCollector&) = delete;
    FileCollector& operator=(const FileCollector&) = delete;
    FileCollector(FileCollector&&) = delete;
    FileCollector& operator=(FileCollector&&) = delete;
    ~FileCollector() = default;

    void CollectFile(uint32_t fileId, size_t fileSize);

    void OnNewChunk(uint32_t fileId, size_t pos, std::vector<uint8_t>&& chunk);

    std::optional<FileSnapshot> GetFile(uint32_t fileId) const;

    bool WaitForCompletion(uint32_t fileId, std::chrono::milliseconds timeout) const;

    void RemoveFile(uint32_t fileId);

    size_t FileCount() const;
};
```

- `CollectFile(id, size)` - creates the structure for a file. A repeated call resets previously collected data (but does **not** break already issued snapshots - they own shared data).
- `OnNewChunk(id, pos, chunk)` - adds a chunk. Any order; overlaps and duplicates are allowed. A chunk extending beyond `fileSize` is truncated; a chunk for an unregistered `id` is ignored; an empty chunk is ignored.
- `GetFile(id)` - a snapshot of the current state, or `nullopt`.
- `WaitForCompletion(id, timeout)` - blocking wait for full assembly. `true` - the file is complete, `false` - timeout or the file is not registered.
- `RemoveFile(id)` - removes the file from the registry. Previously issued snapshots remain valid.
- `FileCount()` - the number of registered files.

### `class FileSnapshot`

```cpp
class FileSnapshot {
public:
    using ChunkMap = std::map<size_t, std::shared_ptr<const std::vector<uint8_t>>>;

    size_t FileSize() const noexcept;

    size_t CollectedBytes() const noexcept;

    bool IsComplete() const noexcept;

    void ForEachChunk(const std::function<void(size_t, std::span<const uint8_t>)>& fn) const;

    std::optional<std::vector<uint8_t>> Materialize() const;
};
```

- `FileSize()` - the declared file size.
- `CollectedBytes()` - how much has been collected so far (may be `< FileSize()`).
- `IsComplete()` - whether all bytes have been received.
- `ForEachChunk(fn)` - iterates over the available contiguous ranges without copying the payload. The callback receives a position and a `std::span`. **The `span` is valid only for the duration of the callback call.**
- `Materialize()` - assembles the entire file into a `vector` (the single unavoidable copy). `nullopt` if the file is not yet complete.

---

## Thread Safety

A two-level scheme:
1. **The file registry** (`std::unordered_map<id, shared_ptr<FileData>>`) is protected by a `std::shared_mutex`:
   - Reads (`GetFile`, `FileCount`, `FindFile`, `WaitForCompletion`) - under `shared_lock`, in parallel;
   - Mutations (`CollectFile`, `RemoveFile`) - under `unique_lock`, exclusively.

2. **Each file** has its own `std::mutex mtx` and `std::condition_variable cv`:
   - `OnNewChunk` calls are serialized per file;
   - `GetFile` holds `mtx` only while copying the interval map (not while processing the payload);
   - `WaitForCompletion` waits on `cv` until full assembly or timeout.

Different files **do not block each other**: `OnNewChunk` for file A does not touch file B's `mtx`, and the registry is taken under `shared_lock` in `FindFile` for a microscopic amount of time.

The immutability of `FileSnapshot` means that after `GetFile`, the snapshot can be read from any number of threads without synchronization.

`FileCollector` and `FileSnapshot` follow the **Rule of 5** (or the "Rule of 6" with the default constructor):

- `FileCollector` has copying/moving disabled (it holds a `std::shared_mutex`, which is neither copyable nor movable);
- `FileSnapshot` has its default constructor `= delete`d - otherwise one could create an "empty" snapshot with a `nullptr` inside, and `IsComplete()` would falsely return `true`, leading to UB in `Materialize()`;
- Copying/moving `FileSnapshot` is allowed (`= default`) - these are cheap operations (a few pointers).

---

## Performance and Complexity

Let `n` be the number of intervals in the file at the moment of the operation, and `k` the number of neighbors affected by an insertion (usually 0, 1, or 2).

| Operation | Complexity | Comment |
|---|---|---|
| `CollectFile` | O(1) + acquiring `unique_lock` | Creates an empty `FileData` |
| `OnNewChunk` | O(log n + k) + O(new range size) | Neighbor merging; `std::move` of the payload |
| `GetFile` | O(n) | Copy of the `shared_ptr` map; the payload is not copied |
| `Materialize` | O(fileSize) | One unavoidable copy |
| `ForEachChunk` | O(n) | No copying |
| `WaitForCompletion` | O(1) + waiting | On a `condition_variable` |
| `FileCount` | O(1) + `shared_lock` | |

Minimizing copies:
- `OnNewChunk` takes `std::vector<uint8_t>&&` - the data is moved into the collector;
- Merging builds a single new `merged` buffer; the old intervals are released;
- `GetFile` shares the payload via `shared_ptr` - the snapshot does not copy bytes;
- `Materialize` copies the payload exactly once (dictated by the return type `std::vector<uint8_t>`).

Minimizing locking:
- `shared_lock` on the registry for all "read" operations;
- the `OnNewChunk` critical section covers only a single file;
- `Materialize` and `ForEachChunk` run **outside** any lock, since the snapshot is already detached from `FileData`.

---

## Edge Cases

| Situation | Behavior |
|---|---|
| Empty chunk | Ignored |
| Chunk for an unregistered `fileId` | Ignored (guards against the "chunk arrives before `CollectFile`" race) |
| `pos >= fileSize` | The chunk is ignored entirely |
| `pos + chunk.size() > fileSize` | The chunk is truncated to `fileSize - pos` |
| `fileSize == 0` | The file is immediately complete; `Materialize()` returns an empty vector |
| Exact duplicate of already collected data | `collectedBytes` does not grow; the interval is not "duplicated" |
| Nested chunk | Same |
| Touching two adjacent intervals | Cascading merge into one |
| Repeated `CollectFile` with the same `id` | Data is reset; old snapshots remain valid |
| `RemoveFile` with live snapshots | Snapshots keep working (they own shared data) |
| `WaitForCompletion` for an unknown `id` | `false` |
| `WaitForCompletion` after `RemoveFile` | `false` on timeout (the file is no longer in the registry) |

---

## Tests

All tests are in `tests/file_collector_test.cpp`; the framework is GoogleTest.

### Functional

1. `EmptyCollector` - empty registry, `GetFile` for an unknown id → `nullopt`.
2. `InOrderChunks` - chunks arrive in order.
3. `OutOfOrderChunks` - chunks in reverse order.
4. `OverlappingChunksTaskExample` - **the example from the spec**.
5. `DuplicateChunksDoNotInflateProgress` - duplicates and nested chunks.
6. `ChunkPastEndIsTruncated` - truncation to `fileSize`.
7. `ChunkStartingPastEndIsIgnored` - `pos >= fileSize` is ignored.
8. `ZeroSizedFileIsImmediatelyComplete` - a zero-size file.
9. `PartialSnapshot` - a partial snapshot; `ForEachChunk` yields the correct intervals.
10. `SnapshotIsStable` - the snapshot does not change upon subsequent insertions.
11. `UnknownFileIsIgnored` - a chunk for an unknown id.
12. `RecollectResetsData` - a repeated `CollectFile` resets the data.
13. `RemoveFileDropsData` - `RemoveFile` deletes the entry.
14. `WaitForCompletionSuccess` - the wait actually wakes up on the signal.
15. `WaitForCompletionTimeout` - timeout and unknown id.
16. `ChunkBridgesTwoIntervals` - cascading merge of two neighbors.
17. `SnapshotSurvivesRemoveFile` - the snapshot remains valid after `RemoveFile`.

### Multithreaded

18. `ConcurrentChunksSameFile` - 8 threads, 1 MiB, ~260 chunks of 4 KiB with a 100-byte overlap, in shuffled order. Verifies that the file is assembled into exactly the expected content.
19. `ConcurrentDifferentFiles` - 16 files of 64 KiB, each assembled by its own thread in reverse order. Verifies that the files do not interfere with each other and are assembled byte-for-byte correctly.

Run all:

```bash
ctest --test-dir out/build/vs2022-x64-debug -C Debug --output-on-failure
```

Or via `--preset`:

```bash
ctest --preset vs2022-x64-debug
```

Or in Visual Studio: **Test → Test Explorer → Run All Tests**.

---

## Build

### Requirements

- **CMake ≥ 3.21** (for presets; without them - ≥ 3.16).
- **A compiler with C++20 support** (for `std::span`):
  - MSVC 19.29+ (Visual Studio 2019 16.10+),
  - GCC 10+,
  - Clang 12+.
- **Git** - on the first build, CMake will download GoogleTest via `FetchContent`.

### Visual Studio 2022

1. Install the **"Desktop development with C++"** workload and the **"C++ CMake tools for Windows"** component.
2. **File → Open → Folder…** → select the project root (where `CMakeLists.txt` is).
3. VS will pick up `CMakePresets.json` automatically; select `vs2022-x64-debug` or `vs2022-x64-release` in the dropdown.
4. `Ctrl+Shift+B` - build.
5. **Test → Test Explorer → Run All Tests** - runs all 19 tests.

### Command Line (Any Platform)

With the Debug configuration:

```bash
cmake --preset vs2022-x64-debug
cmake --build --preset vs2022-x64-debug
ctest --preset vs2022-x64-debug --output-on-failure
```

With the Release configuration:

```bash
cmake --preset vs2022-x64-release
cmake --build --preset vs2022-x64-release
ctest --preset vs2022-x64-release --output-on-failure
```

### Without Presets (Classic CMake)

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

---

## Limitations and Possible Improvements

Deliberately **not** implemented (outside the scope of the spec):
- **Networking** - not required by the problem statement.
- **Disk writes** - the collector assembles data in memory; the logic of saving to disk is the caller's responsibility.
- **Memory limits** - if chunks arrive with large gaps, memory is spent only on the actually received intervals (not on the entire "hole"), but the total across all files is not capped.
- **Persistence** - the registry lives in process memory.

Possible improvements:
- **A waiting `GetFile`** - if you really need "get the completed file or wait", the `WaitForCompletion` + `GetFile` combination covers the scenario, but a `GetFileOrWait(id, timeout)` could be added.
- **LRU eviction** for the registry if there are very many files.
- **`std::pmr` allocators** - to reduce fragmentation with a large number of small chunks.
- **`ForEachChunk` with an external callback** - the iteration currently runs over a `map` taken from an immutable snapshot, so it is safe.

---

## License / Authorship

Test assignment. Author: Vladislav S. Kuropatin, a second-year student at RTU MIREA.

---

## Contacts

I am open to constructive criticism and suggestions for improving the code. If you found an error or know how to make something better - please contact me!

[![Telegram](https://img.shields.io/badge/-MordaRedFox-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MordaRedFox)
&nbsp;
[![Email](https://img.shields.io/badge/-mordaredfox@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mordaredfox@gmail.com)
