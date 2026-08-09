# Benchmarks and validation

The figures below are measurements from an Intel Core i7-12700K (3.6 GHz). They are useful as a record of this build and workload, not as universal engine ratings or cross-machine comparisons.

## Move generation

The perft benchmark recursively generates legal moves, makes every move, and undoes it before visiting the next node. It therefore exercises legal move generation and reversible position updates together, including special-move handling.


| Measurement      | Result              |
| ---------------- | ------------------- |
| Perft throughput | ~47 million nodes/s |


This is not a playing-strength metric. Perft throughput changes with the position, depth, compiler, CPU instruction set, build configuration, and whether a benchmark makes moves at leaf nodes. The included benchmark does make and undo moves throughout the recursion.

Run it from a configured build directory:

```bash
./benchmarks/perft
```



## Search throughput

The latest recorded engine version searched roughly **4-5 million nodes/s**. Search NPS varies more than perft because the workload depends on the position, transposition-table hit rate, pruning, and evaluation cost.

## Playing-strength estimate

The latest recorded engine version was tested in a local cutechess tournament against Baislicka and Robocide. Opening positions were drawn from Lichess games in which both players were rated above 2000, and the opening set was checked for color balance through self-play.


| Player        | Local estimate | Score  | Games |
| ------------- | -------------- | ------ | ----- |
| Minimax 0.3.2 | 2220.0         | 1102.5 | 2000  |
| Baislicka     | 2197.5         | 1003.0 | 2000  |
| Robocide      | 2172.0         | 894.5  | 2000  |


Each engine pairing played 1,000 games at 200 ms per move. The ~2220 result is a local, pool-relative Elo estimate. It is not an official rating: the reference engines' published CCRL ratings were obtained under a different hardware and time-control environment.

## Correctness checks

Unit tests cover position state, legal moves, Zobrist hashing, incremental evaluation, and search behavior. Perft compares visited node counts against known values and exercises special moves extensively.

From the build directory:

```bash
ctest --output-on-failure
./tests/unit_tests
./benchmarks/perft
./benchmarks/pruning
```



## Reproducing measurements

Configure a Release build to use the project’s optimized engine flags:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

The default configuration enables native-architecture optimizations and BMI2 support when the compiler supports them. Record the CPU, compiler and version, CMake build type, `ENABLE_NATIVE` and `ENABLE_BMI2` values, and benchmark arguments when comparing future results.