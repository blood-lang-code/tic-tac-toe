# Testing Tic Tac Toe

Follow [setup](development.md) and run these commands from the root. The second enables native guard checks.

```sh
blood test --engine native engine.blood main.blood theme.blood web.blood site/main.blood
blood test --engine native engine.blood main.blood theme.blood web.blood site/main.blood --guard
```

## What the engine verifies

[The tests](../engine.blood) count positions and full histories separately. Different move orders can reach the same board.

| Check | Expected result |
| --- | --- |
| Local positions | 5,478 distinct boards and 16,167 legal moves |
| Complete local histories | 131,184 X wins, 77,904 O wins and 46,080 draws |
| Human X against Unbeatable | 368 losses, 153 draws and no wins |
| Human O against Unbeatable | 82 losses, 10 draws and no wins |

The independent check computes rows, columns and diagonals from coordinates. It compares those results with the engine's winning masks at each step. The traversal tests every available human choice against the configured computer policy, including the computer's opening when the human plays O. These counts describe gameplay outcomes. They do not measure source coverage.

[Match tests](../main.blood) cover score transitions, undo, mode changes and restarts. The [surface test](../theme.blood) opens a real Blood UI surface at four widths, verifies controls, presses the center square, checks the computer response and resizes the board. A [host test](../site/main.blood) checks browser entry points and the absence of the experiment badge.

## Browser checks

Serve `public/` over HTTP. Repeat on the [deployed site](https://blood-lang-code.github.io/tic-tac-toe/). Number the squares 1 through 9 in reading order.

| Action | Expected behavior |
| --- | --- |
| Local play, select 1, 4, 2, 5, 3 | X wins on the top row. Empty squares become inactive. The next round starts with X ahead by one. |
| Local play, select 1, 2, 3, 5, 4, 6, 8, 7, 9 | The board is a draw. Both scores stay unchanged. |
| Local play, select 1, 2, 3, 4, 7, 6, 9, 8, 5 | X completes both diagonals on the final move. All five winning cells are highlighted. |
| Restart a round with X leading 1–0 | The board clears and the 1–0 lead remains. **Reset score** returns both players to zero. |
| Give one side a second win | The match ends. **Rematch** starts a new match with the same mode and a fresh score. |
| Play each difficulty as both symbols | X opens. The computer replies once to a legal move unless the round is over. |
| Undo a win | The previous turn and score return together. In solo play one undo includes the CPU reply. |
| Resize during play | The board, mode and score stay intact. |
| Reload | A new match starts. The URL contains no saved state. |

Check Tab, Enter, Space, the 1–9 keys and U for undo. At phone width, verify target sizes, both symbols, the disabled occupied cells and the win highlight. Check reduced motion and the four navigation links. A passing native test cannot confirm a real browser loaded Wasm.
