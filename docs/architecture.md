# From a board to a browser link

The native Blood executable generates the game before deployment. GitHub Pages serves the result. A keyboard selection or tap follows an ordinary link, so the computer can appear to move immediately without running a search in the browser.

## One move

1. [The engine](../engine.blood) stores X and O in two nine-bit masks. A square is a single bit, starting at the top left and proceeding in reading order. The board key is `x * 512 + o`.
2. `Board.play` rejects an invalid mask, occupied cell or completed game. A valid move updates one mask and increments the move count. The engine combines every winning line so the last move can light up two diagonals.
3. In solo mode, `advance` includes the computer's reply if the round is still open. Easy takes immediate wins. Medium also blocks direct threats. Unbeatable uses memoized negamax, a form of minimax. The move order breaks ties deterministically.
4. `positions` visits each reachable board once. [The view](../main.blood) emits a link for each legal choice. The destination fragment identifies the board to show. Occupied and completed cells have no move links.

## A match

The page selects a mode, human symbol where applicable, and the score entering the round. Four possible starting scores combine with one local and six solo configurations. This yields 28 playable pages. An X or O win advances the score, a draw repeats the current score, and the first side with two wins takes the match.

For example, `local-10.html#b512` means X led 1–0 entering a local round and has just marked the top-left square. The fragment key is `1 * 512 + 0`. Selecting **Restart round** keeps the 1–0 lead. **Reset score** returns to the opening board at 0–0. Changing the opponent, difficulty or human symbol starts a fresh match.

A shared URL restores a position and score. Browser history can undo navigation. There is no account, synchronized opponent or external score database.

## Rendering

[The serializer](../web.blood) writes elements and escapes text and attributes. [The theme](../theme.blood) generates the presentation rules. The browser selects a board by URL fragment, with an opening board for a fresh visit. Keep links between game pages relative so they resolve at the deployment subpath and in an extracted download.

This strategy trades a larger document for simple hosting and deterministic input. Changing the board size, scoring rules or number of modes can multiply the output. See [engineering notes](../INDICES.md) for the browser host investigation, measured state counts and design trade-offs.
