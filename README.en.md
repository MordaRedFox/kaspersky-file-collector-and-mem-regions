<div align="center">

# FileCollector && MemRegions

## Сменить язык: [Русский](README.md)

</div>

This repository contains solutions to two technical tasks for the C++ Developer internship selection process at Kaspersky Lab.

---

## Project Structure

```bash
.
├── docs/
│   └── technical_specifications.pdf
│
├── FileCollector/
│   ├── include/
│   │   └── file_collector.h         // public API (FileCollector, FileSnapshot)
│   │
│   ├── src/
│   │   └── file_collector.cpp       // implementation
│   │
│   ├── tests/
│   │   └── file_collector_test.cpp  // GoogleTest-based tests
│   │
│   ├── CMakeLists.txt
│   ├── CMakePresets.json
│   ├── LICENSE
│   ├── README.en.md
│   └── README.md
│
├── MemRegions/
│   ├── bin/
│   │   └── MemRegions.exe           // prebuilt Release binary
│   │
│   ├── include/
│   │   └── memregions/
│   │       ├── application.h        // Application
│   │       ├── common.h             // MemoryRegion, UniqueProcessHandle
│   │       ├── process_locator.h    // IProcessLocator + WindowsProcessLocator
│   │       ├── protection.h         // kReadableMask, IsReadableRegion, description
│   │       ├── region_scanner.h     // IRegionScanner + WindowsRegionScanner
│   │       └── reporter.h           // IReporter + ConsoleReporter
│   │
│   ├── src/
│   │   ├── application.cpp          // orchestration
│   │   ├── main.cpp
│   │   ├── process_locator.cpp
│   │   ├── protection.cpp
│   │   ├── region_scanner.cpp
│   │   └── reporter.cpp
│   │
│   ├── CMakeLists.txt
│   ├── CMakePresets.json
│   ├── LICENSE
│   ├── README.en.md
│   └── README.md
│
├── .gitignore
├── LICENSE
├── README.en.md
└── README.md
```

---

## FileCollector

A thread-safe `FileCollector` class that assembles a file from chunks arriving over the "network" in arbitrary order. Chunks may overlap, be duplicated, and arrive with gaps. A single file can be assembled by multiple threads concurrently; different files are synchronized independently and do not interfere with each other.

---

## MemRegions

A console utility that, given a **PID** or a **process name**, prints to the console only those virtual memory regions of the target process that can be read via `ReadProcessMemory` without an access error. For each region, it prints the start address, end address, size, and protection attributes.

---

## License / Authorship

Test assignment. Author: Vladislav S. Kuropatin, a second-year student at RTU MIREA.

---

## Contacts

I am open to constructive criticism and suggestions for improving the code. If you found an error or know how to make something better - please contact me!

[![Telegram](https://img.shields.io/badge/-MordaRedFox-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MordaRedFox)
&nbsp;
[![Email](https://img.shields.io/badge/-mordaredfox@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mordaredfox@gmail.com)
