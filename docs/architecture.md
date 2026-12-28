# One game running in WebAssembly

The native [host generator](../site/main.blood) creates a small entry document with Blood's HTML package and copies Blood's browser modules, shader and license notices. GitHub Pages serves these files plus `surface.wasm`. The published app has no custom JavaScript or server process.

## One move

1. Blood's [official browser host](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/ui/web/js/host.js) loads the Wasm module, maps pointer coordinates or accessibility actions and schedules frames.
2. [The exported surface](../web.blood) keeps the game model and `ui.web.Surface` together. Its exports follow the [upstream example](https://github.com/anomalyco/blood/blob/v0.0.25/tools/ui-preview/frame.blood), copyright 2026 Anomaly, under the [MIT license](../LICENSE). Each call borrows the handle's state and restores it on exit.
3. [Blood UI](../theme.blood) associates each stable button key with a message. The [reducer](../main.blood) validates the move and records one previous board. [The engine](../engine.blood) represents X and O with two nine-bit masks and resolves any CPU reply on the spot. Unbeatable uses memoized negamax.
4. The reducer updates the score once. The next draw emits controls and canvas strokes, including every completed winning line. The host paints the frame and mirrors controls for keyboard and screen reader access.

## State lifetime

A draw preserves the score. Restart clears the current round. Reset clears the match. The second win ends a match. Undo rolls back one human action, including the CPU reply and any point earned. Changing modes or symbols starts a new match.

The game keeps state in memory across redraws and resizes. Reloading starts fresh. Old filenames still load the app but no longer encode a mode or score, and fragments do not restore positions. Use Undo instead of browser Back.

## Boundary

All game decisions and drawing instructions live in Blood. Browser loading, input translation and rendering use only the official runtime. The [workflow](../.github/workflows/pages.yml) checks its bytes against pinned sources. See [INDICES.md](../INDICES.md) for measurements and migration trade-offs.
