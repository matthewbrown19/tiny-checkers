[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
![entry rank](https://make.fun/badge/tiny-checkers-01-run-20261201/matthewbrown19/tiny-checkers/rank.svg)
![entry reward](https://make.fun/badge/tiny-checkers-01-run-20261201/matthewbrown19/tiny-checkers/reward.svg)

# Tiny Checkers

A deterministic English draughts engine for make.fun's December 2026 Tiny Checkers competition. Run `python3 main.py` with Python 3.13 and the game server in `MAKEFUN_ENV_URL`.

The engine generates compulsory jump routes on padded bitboards and searches with iterative deepening, a transposition table and capture extensions. It allocates a fixed node pool across each trial. Before the opening ballot arrives, it solves the two-piece and two-against-one endings and the four-king ending. Endgame distances account for the forty-ply capture clock.

The entrypoint is packed with the competition kit and uses the Python standard library. Released under the MIT License.

## Engine notes

The readable source is kept beside the packed entrypoint; the shipped main.py is its kit-packed form. In practice trials the engine scores a mean Elo of about 1327, above the node-32k house engine.

## Running the engine

Launch `main.py` with Python 3.13.
Set `MAKEFUN_ENV_URL` to the address of the game server.
The search budgets work in fixed node counts and never reads the clock, so move choices are deterministic.
