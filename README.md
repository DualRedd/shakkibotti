# ChessBot

A performance-focused C++20 chess engine with a graphical interface and a Universal Chess Interface (UCI) command-line mode.

[CI](https://github.com/DualRedd/chessbot/actions/workflows/CI.yml)
[codecov](https://codecov.io/gh/DualRedd/chessbot)

## Highlights

- Bitboard board representation with magic-bitboard sliding attacks and BMI2/PEXT support where available
- Legal move generation for all chess rules, including castling, en passant, and promotion
- Iterative-deepening alpha-beta / PVS search with transposition tables, quiescence search, SEE, move ordering, and selective pruning
- Incremental, phase-aware evaluation with cached pawn-structure analysis
- SFML/TGUI graphical board with human, built-in AI, and Linux UCI-engine players
- UCI command-line engine for tournaments and automated testing

## Results

Measurements were recorded on an Intel Core i7-12700K (3.6 GHz):

- **~47M perft nodes/s** for legal move generation plus make/undo
- **~5M search nodes/s** for the latest recorded engine version (v0.3.2)
- **~2220 local Elo estimate** from 2,000 cutechess games against Baislicka and Robocide at 200 ms/move

These measurements are workload- and platform-specific. See [Benchmarks and validation](docs/benchmarks.md) for methodology, commands, and limitations.

## Documentation

- [Engine](docs/engine.md): board representation, search, evaluation, and interfaces
- [Architecture](docs/architecture.md): project components and runtime flow
- [Benchmarks and validation](docs/benchmarks.md): performance figures, playing-strength estimate, and test commands
- [Archived Finnish documentation](docs/archive/fi-course/README.md)

## Build from source

### Linux (GCC or Clang)

Prerequisites:

- C++20-capable GCC or Clang
- CMake 3.16 or newer
- Git, for CMake FetchContent dependencies
- SFML [build dependencies](https://www.sfml-dev.org/tutorials/3.0/getting-started/cmake/#requirements)

On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install \
    libxrandr-dev \
    libxcursor-dev \
    libxi-dev \
    libudev-dev \
    libfreetype-dev \
    libflac-dev \
    libvorbis-dev \
    libgl1-mesa-dev \
    libegl1-mesa-dev
```

Configure and build:

```bash
git clone https://github.com/DualRedd/chessbot.git
cd chessbot
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Run the GUI, UCI engine, tests, or benchmarks:

```bash
./build/chess_gui
./build/minimax_cli
ctest --test-dir build --output-on-failure
./build/benchmarks/perft
./build/benchmarks/pruning
```

To generate coverage reports, configure with `-DENABLE_COVERAGE=ON`. Coverage instrumentation disables performance-oriented optimization flags.

### Windows (MSVC)

Windows support is experimental. The project is primarily developed and tested on Linux with GCC.

Prerequisites:

- Visual Studio 2022 or newer with the Desktop development with C++ workload
- CMake 3.16 or newer
- Git

From an x64 Native Tools Command Prompt:

```powershell
git clone https://github.com/DualRedd/chessbot.git
cd chessbot
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Run the GUI:

```powershell
.\build\Release\chess_gui.exe
```

MSVC builds do not support the coverage configuration.