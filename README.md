<div align="center">

# One Last Gamble

[![CI](https://github.com/Scarlet002/one-last-gamble/actions/workflows/ci.yml/badge.svg)](https://github.com/Scarlet002/one-last-gamble/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/Scarlet002/one-last-gamble/branch/main/graph/badge.svg)](https://codecov.io/gh/Scarlet002/one-last-gamble)
[![clang-tidy](https://img.shields.io/badge/clang--tidy-enabled-brightgreen.svg)](.clang-tidy)
[![ASan](https://img.shields.io/badge/ASan-enabled-brightgreen.svg)](.github/workflows/ci.yml)
[![UBSan](https://img.shields.io/badge/UBSan-enabled-brightgreen.svg)](.github/workflows/ci.yml)
[![libFuzzer](https://img.shields.io/badge/fuzzing-libFuzzer-orange.svg)](fuzz/)

[![C++23](https://img.shields.io/badge/C%2B%2B-23-blue.svg)](https://en.cppreference.com/w/cpp/23)
[![CMake](https://img.shields.io/badge/CMake-3.20%2B-blue.svg)](https://cmake.org)
[![clang-cl](https://img.shields.io/badge/clang--cl-18%2B-blue.svg)](https://clang.llvm.org/)
[![vcpkg](https://img.shields.io/badge/vcpkg-manifest-blue.svg)](https://vcpkg.io)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**A turn-based game inspired by *Buckshot Roulette*, built in C++23 with SFML and modern engineering practices.**

[Features](#-features) • [Screenshots](#-screenshots) • [Architecture](#-architecture--engineering) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Credits](#-credits--third-party-notices)

</div>

---

## ✨ Features

- **Turn-based gameplay:** Player and Computer take turns shooting at themselves or the opponent, managing HP, and deciding when to spend items.
- **Dynamic Magazine:** Generated at the start of each round (2 to 8 shells, mix of live and blank rounds) so risk/reward changes every turn.
- **Health System:** Both sides start with 5 HP; taking a live shot deals damage, and reaching 0 HP ends the match.
- **Item System (6 items):**
  - **Saw:** Doubles the damage of the current live shell for this turn.
  - **Beer:** Ejects and reveals the next shell from the chamber without firing it.
  - **Magnifier:** Lets you inspect whether the current shell in the chamber is live or blank.
  - **Cellphone:** Reveals information about one of the upcoming shells in the magazine.
  - **Handcuffs:** Skips the opponent's next turn.
  - **Inverter:** Flips the state of the current shell (live becomes blank, blank becomes live).
- **AI Opponent:** 3 difficulty levels (Easy, Normal, Hard) with distinct decision strategies (e.g., probability evaluation, target selection, and item usage).
- **Dual Interface:** Playable in both a Console UI and an SFML 3 graphical UI.
- **Serialization:** Save and load match snapshots in JSON or TXT formats.
- **Autosave:** Asynchronous background saves after turns using `std::jthread`.
- **Data Validation:** Integrity and schema/value checks on snapshots during load/save to reject corrupted states.

## 📸 Screenshots

| SFML Graphical UI | Console UI |
| :---: | :---: |
| ![SFML Gameplay](screenshots/sfml-gameplay.png) | ![Console Mode](screenshots/console-ui.png) |

*(Replace the filenames above with the actual files inside your `screenshots/` directory. If you have more images, just add another row to the table.)*

## 🏗️ Architecture & Engineering

One Last Gamble is my first large C++ project and main learning playground for clean architecture and reliable tooling:

- **Layered architecture** separating game logic, AI strategies, serialization, and UI (Console / SFML).
- **Design patterns** used where they fit naturally (Strategy, Command, Observer, State).
- **Automated testing** with Google Test / CTest and snapshot validation.
- **Code quality & safety** enforced via GitHub Actions CI, `clang-tidy`, `clang-format`, ASan, UBSan, and libFuzzer.

## 🛠️ Tech Stack

| Category | Tools & Libraries |
| :--- | :--- |
| **Language** | C++23 (`std::jthread`, `std::atomic`, `std::mutex`, `std::filesystem`, RAII) |
| **Build & Packages** | CMake >= 3.20, Ninja, vcpkg (manifest mode) |
| **Compiler & Analysis** | `clang-cl` (LLVM 18+), `clang-tidy`, `clang-format`, `clangd` |
| **Libraries** | SFML 3, `nlohmann/json`, `Boost.StaticString` |
| **Testing & Fuzzing** | Google Test, CTest, libFuzzer |
| **CI/CD** | GitHub Actions, Codecov |

## 🚀 Getting Started

### Quick Start

Download the latest executable (`.exe`) from the [Releases](https://github.com/Scarlet002/one-last-gamble/releases) tab and run it.

### Build from Source

<details>
<summary><b>Click to expand prerequisites and build commands</b></summary>

**Prerequisites:**

- Visual Studio 2022 (MSVC toolchain)
- LLVM/Clang (`clang-cl`, `clang-tidy`)
- CMake >= 3.20
- Ninja
- vcpkg (clone to `C:/Program Files/Microsoft Visual Studio/2022/Community/VC/vcpkg` or set `VCPKG_ROOT`)

**Build:**

```bash
git clone https://github.com/Scarlet002/one-last-gamble.git
cd one-last-gamble
cmake --preset x64-debug-ninja
cmake --build build/x64-debug-ninja --parallel
```

</details>

## 🙏 Credits & Third-Party Notices

- **[SFML](https://www.sfml-dev.org/)** ([GitHub](https://github.com/SFML/SFML)) — graphical windowing, rendering, and input handling (SFML 3).
- **[JSON for Modern C++ (`nlohmann/json`)](https://json.nlohmann.me/)** ([GitHub](https://github.com/nlohmann/json)) — JSON serialization and deserialization for game snapshots.
- **[Boost](https://www.boost.org/)** ([GitHub](https://github.com/boostorg/boost) / [StaticString](https://github.com/boostorg/static_string)) — fixed-capacity string utilities (`Boost.StaticString`) used alongside standard C++23 containers.
- **Jersey Font (Soft Type Project)** ([GitHub](https://github.com/scfried/soft-type-jersey)) — Copyright 2023 The Soft Type Project Authors, distributed under the **SIL Open Font License, Version 1.1** (`assets/fonts/OFL.txt`).

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.

## 👤 Author

**Szymon Emil Talik**
