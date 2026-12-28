# Tic Tac Toe

[![Blood Pages](https://github.com/blood-lang-code/tic-tac-toe/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/blood-lang-code/tic-tac-toe/actions/workflows/pages.yml) · [Blood 0.0.25](workspace.blood) · [MIT](LICENSE)

**[Play now](https://blood-lang-code.github.io/tic-tac-toe/)** · [Engineering notes](INDICES.md) · [All experiments](https://blood-lang-code.github.io/)

Tic Tac Toe runs in your browser using **Blood UI and WebAssembly**. Play against a friend on the same device or take on a computer opponent. The Blood program draws the board, processes each move and computes the computer's response as you play.

| Desktop | Mobile |
| --- | --- |
| ![X wins both diagonals with one move in local play](https://github.com/user-attachments/assets/d9adecb3-00e5-4762-b863-ad7fe0854a43) | ![Playing O against the Medium computer opponent](https://github.com/user-attachments/assets/2a6e3ed8-5df4-4325-a20d-63a2d2112466) |

## How to play

Choose **2 players** for a shared board. Choose **Vs CPU** to play as X or O against one of three opponents.

| Opponent | What to expect |
| --- | --- |
| Easy | Takes a winning move but can miss a threat. |
| Medium | Blocks an immediate loss. Try creating two threats at once. |
| Unbeatable | Searches to the end with memoized minimax. A draw is the best possible result. |

X starts. Three in a row wins the round. Win two rounds to take the match. A draw preserves the score. Tap a square, use Tab and Enter, or press 1 through 9 in reading order. **Undo** or U takes back a turn, including a computer reply. Restart keeps the score. Reset score starts a fresh match.

## Run locally

[Install Blood 0.0.25 and stage the verified UI packages](docs/development.md). The build requires Clang and wasm-ld. From the repository root run these commands.

```sh
blood test --engine native engine.blood main.blood theme.blood web.blood site/main.blood
blood check engine.blood main.blood theme.blood web.blood site/main.blood
blood lint engine.blood main.blood theme.blood web.blood site/main.blood
mkdir -p public
blood build ttt --emit cdylib --target wasm32 --release -o public/surface.wasm
blood run site --release
```

Serve `public/` through a static HTTP server. Use a browser with JavaScript and WebAssembly enabled.

## Inside the game

This project explores how much of an interactive game can live in Blood. All authored code is Blood, including the [engine](engine.blood), [match model](main.blood), [controls and drawing](theme.blood), [Wasm exports](web.blood) and [host generator](site/main.blood). The browser loads six unchanged JavaScript modules and a shader from the official Blood distribution. CI verifies these files against pinned upstream sources.

The tests cover all 255,168 complete local game histories, every human continuation against Unbeatable as both symbols and the real Blood web surface at four widths. Successful builds on `main` publish to GitHub Pages.

Matches live in memory. Reloading, changing mode or switching symbols starts fresh. Old page paths open the default game. Upcoming work includes measuring cold starts on physical phones and exploring saved positions through official host APIs.

[Architecture](docs/architecture.md) · [Development](docs/development.md) · [Testing](docs/testing.md) · [Deployment and rollback](docs/deployment.md) · [Agent guide](AGENTS.md)

## Community

Start with [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md). Report vulnerabilities [privately](SECURITY.md). See [changes](CHANGELOG.md) and the [MIT license](LICENSE).

Thanks to the [Blood contributors](https://github.com/anomalyco/blood) for the compiler, standard library and language guides.
