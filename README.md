# Connect Four with a one-move lookahead AI

A playable Connect Four board in plain Python with a simple rule-based opponent.

## How the AI decides

`aiMove` looks one move ahead, in this order:

1. If it can win this turn, it plays the winning column.
2. Otherwise, if the opponent could win next turn, it blocks that column.
3. Otherwise it plays a random legal column.

It finds winning columns by trying each legal move on the board, checking for four in a row in every direction, then undoing the move.

## Why I built it

To see how far explicit rules get before search is needed. This opponent never misses an immediate win or block, but it cannot plan two moves ahead, which is exactly the gap that minimax search fills.

## Run

```bash
python3 -i FourInARow.py
>>> b = Board(7, 6)
>>> b.hostGame()
```
