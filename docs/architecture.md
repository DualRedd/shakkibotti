# Architecture

The project separates chess rules and search from the GUI, allowing the same engine to be used through both the graphical application and the UCI command-line program.

## Components

| Component | Location | Responsibility |
| --- | --- | --- |
| Chess core | `include/core/`, `src/core/` | Board representation, bitboard utilities, legal move generation, position updates, player interfaces, and UCI player integration |
| Search engine | `include/engine/`, `src/engine/` | Minimax/alpha-beta search, move ordering, transposition and pawn hash tables, static exchange evaluation, and evaluation |
| GUI | `include/gui/`, `src/gui/` | SFML/TGUI board, player configuration, game lifecycle, and asynchronous AI move computation |
| CLI | `src/cli/` | UCI adapter for the built-in engine |
| Tests | `tests/` | GoogleTest coverage for positions, move generation, hashing, evaluation, and search behavior |
| Benchmarks | `benchmarks/` | Google Benchmark workloads for perft and pruning behavior |

## Runtime flow

```mermaid
flowchart LR
    GUI[chess_gui] --> Players[Player implementations]
    CLI[minimax_cli] --> Engine[Minimax engine]
    Players --> Engine
    Players --> ExternalUCI[External UCI engine]
    Engine --> Core[Chess core]
    Core --> Position[Position and move generation]
```

The GUI configures player instances through the shared player interface. A built-in player delegates move selection to the minimax engine, while the Linux UCI player adapter can start and communicate with an external engine. Both paths operate on the same core position and move representation.

## Build targets

CMake builds `chess_core` as a static implementation library used by:

- `chess_gui`, the graphical application
- `minimax_cli`, the built-in UCI engine
- `unit_tests`, when tests are enabled
- `perft` and `pruning`, when benchmarks are enabled

Release builds enable project-specific optimization flags for engine targets. On supported compilers, these include `-O3`, LTO, loop unrolling, frame-pointer omission, section garbage collection, `-march=native`, and BMI2/PEXT support.
