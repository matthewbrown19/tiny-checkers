# Tiny Checkers

A deterministic English draughts engine for make.fun’s December 2026 Tiny Checkers competition. Run `python3 main.py` with Python 3.13 and the game server in `MAKEFUN_ENV_URL`.

The engine generates compulsory jump routes on padded bitboards and searches with iterative deepening, a transposition table and capture extensions. It allocates a fixed node pool across each trial. Before the opening ballot arrives, it solves the two-piece and two-against-one endings and the four-king ending. Endgame distances account for the forty-ply capture clock.

The entrypoint is packed with the competition kit and uses the Python standard library. Released under the MIT License.
