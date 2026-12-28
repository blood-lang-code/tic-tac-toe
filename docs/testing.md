# Testing Tic Tac Toe

Run `blood test --engine native` from the repository root. For a focused check of the game and serializer, run `blood test --engine native engine.blood web.blood`. A manual CI run adds `blood test --engine native --guard`.

## What the engine verifies

[The tests](../engine.blood) count positions and full histories separately. Different move orders can reach the same board.

| Check | Expected result |
| --- | --- |
| Local positions | 5,478 distinct boards and 16,167 legal moves |
| Complete local histories | 131,184 X wins, 77,904 O wins and 46,080 draws |
| Human X against Unbeatable | 368 losses, 153 draws and no wins |
| Human O against Unbeatable | 82 losses, 10 draws and no wins |

The independent check computes rows, columns and diagonals from coordinates. It compares those results with the engine's winning masks at each step. The traversal tests every available human choice against the configured computer policy, including the computer's opening when the human plays O. These counts describe gameplay outcomes. They do not measure source coverage.

[View tests](../main.blood) check score transitions, the 28 distinct route names and the number of legal move links per position. [Serializer tests](../web.blood) check escaping of text and quoted attributes. Browser checks cover layout, navigation and the controls a player actually sees.

## Browser checks

Run `blood run --release` and open `public/index.html`. Repeat on the [deployed site](https://blood-lang-code.github.io/tic-tac-toe/). Number the squares 1 through 9 in reading order.

| Action | Expected behavior |
| --- | --- |
| Local play, select 1, 4, 2, 5, 3 | X wins on the top row. Empty squares become inactive. The next round starts with X ahead by one. |
| Local play, select 1, 2, 3, 5, 4, 6, 8, 7, 9 | The board is a draw. Both scores stay unchanged. |
| Local play, select 1, 2, 3, 4, 7, 6, 9, 8, 5 | X completes both diagonals on the final move. All five winning cells are highlighted. |
| Restart a round with X leading 1–0 | The board clears and the 1–0 lead remains. **Reset score** returns both players to zero. |
| Give one side a second win | The match ends. **Rematch** starts a new match with the same mode and a fresh score. |
| Play each difficulty as both symbols | X opens. The computer replies once to a legal move unless the round is over. |
| Refresh a midgame URL, then use Back after another move | Refresh restores the same board. Back restores the prior position. |

Use Tab, Shift+Tab and Enter without a pointer. Check focus visibility, square names and the current turn heading. At phone width, test touch targets and ensure the board fits without horizontal scrolling. With reduced motion enabled, check that the winner remains clear. Follow the source, language, learning notes and homepage links.
