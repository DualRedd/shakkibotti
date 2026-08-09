# Engine

ChessBot is a C++20 chess engine with a graphical front end and a UCI command-line interface. The engine is designed around efficient board updates and search rather than around a chess-library dependency.

## Position and move generation

The board is represented with bitboards. The move generator handles legal moves, check evasions, captures, and quiet moves, including castling, en passant, and promotion.

Sliding-piece attacks use precomputed lookup tables. On x86 builds with BMI2 support enabled, the engine uses `pext` to index those tables; otherwise it uses magic-bitboard multiplication and shifts. Compile-time templates specialize common move-generation paths such as piece type, side, and move category.

Moves are encoded compactly. Search traverses positions by making and undoing moves, updating the board state and derived values incrementally.

## Search

The main search is iterative-deepening alpha-beta with Principal Variation Search (PVS). Iterative deepening produces a usable result at every completed depth, supports time-limited search, and improves move ordering for later iterations.

Search performance is supported by:

- A transposition table keyed by an incrementally maintained 64-bit Zobrist hash
- Transposition-table, MVV-LVA, killer, and history move ordering
- Quiescence search to avoid evaluating tactically unstable positions
- Static Exchange Evaluation (SEE) to classify captures and filter losing exchanges
- Delta pruning in quiescence search and futility pruning in the main search
- Check extensions, late-move reductions, and null-move pruning

The engine also exposes search statistics including depth, alpha-beta and quiescence node counts, transposition-table hits and cutoffs, evaluation, and elapsed time.

## Evaluation

The evaluation function combines material, phase-aware piece-square tables, and positional terms. Pawn structure considers defended, doubled, tripled, backward, isolated, and passed pawns. The implementation maintains the general evaluation incrementally as moves are made and undone.

Pawn-structure evaluation is cached in a dedicated pawn hash table. This avoids repeatedly computing an expensive term that changes relatively infrequently during a search.

## Interfaces

`minimax_cli` exposes the engine through the Universal Chess Interface (UCI), allowing it to run in engine-testing tools or against other UCI engines. It accepts positions in standard UCI workflows and reports iterative-search information and its selected move.

`chess_gui` provides an SFML/TGUI board interface. It supports human players, the built-in minimax engine, and—on Linux—an external command-line UCI engine as a player.
