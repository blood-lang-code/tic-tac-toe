# Tic Tac Toe

[![Blood Pages](https://github.com/blood-lang-code/tic-tac-toe/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/blood-lang-code/tic-tac-toe/actions/workflows/pages.yml) · [Blood 0.0.25](package.blood) · [MIT](LICENSE)

**[Play now](https://blood-lang-code.github.io/tic-tac-toe/)** · [Engineering notes](INDICES.md) · [All experiments](https://blood-lang-code.github.io/)

Can a game respond to every move without running a script or calling a server? Experiment 001 uses Blood to work out each legal position before the game reaches your browser. Every empty square links to a valid next position. A computer reply is part of the same move.

| Desktop | Mobile |
| --- | --- |
| ![X wins the first round down the left column](https://github.com/user-attachments/assets/9bfba984-76d2-4e49-8b08-049d5232ce80) | ![Playing O against the computer on Medium](https://github.com/user-attachments/assets/ccea20b9-7078-4057-b810-8f1d4036e0e1) |

## How to play

Choose [two players](https://blood-lang-code.github.io/tic-tac-toe/local.html) to share one device. For solo play, choose X or O and set the difficulty.

| Opponent | What to expect |
| --- | --- |
| [Easy](https://blood-lang-code.github.io/tic-tac-toe/) | Takes an immediate win but can miss a threat. |
| [Medium](https://blood-lang-code.github.io/tic-tac-toe/medium.html) | Blocks an immediate loss. Try setting up two threats at once. |
| [Unbeatable](https://blood-lang-code.github.io/tic-tac-toe/perfect.html) | Searches to the end with memoized minimax. A draw is the best possible result. |

X starts. Three in a row wins the round. Win two rounds to take the match. A draw preserves the score. Tap a square or use Tab and Enter. Back undoes a turn. Copy the address to share a position and score. Changing the opponent, symbol or difficulty starts a new match.

## Run locally

Install [Blood 0.0.25](https://github.com/anomalyco/blood/tree/v0.0.25#readme) and Clang 16 or later. From the repository root, run the following commands.

```sh
blood test --engine native
blood check
blood lint
blood run --release
```

Open `public/index.html`. These static files work offline. No web server or dependency installation is required after setup.

## Inside the experiment

[engine.blood](engine.blood) owns moves, search and the independent test oracle. [main.blood](main.blood) builds the scoreboard, controls and links. [web.blood](web.blood) and [theme.blood](theme.blood) serialize typed elements and styles. Tests live beside the implementation.

The test suite checks all 255,168 local game histories and every human line against Unbeatable as either symbol. GitHub Actions checks pull requests and publishes successful builds on `main` to Pages.

Precomputation keeps play deterministic but increases document size. Local play includes all 5,478 boards. Scores are part of the URL, with no account, online matchmaking or cross-device sync. Blood is pre-alpha. The next performance question is how much splitting the local board file would help on low-memory phones.

[Architecture](docs/architecture.md) · [Development](docs/development.md) · [Testing](docs/testing.md) · [Deployment and rollback](docs/deployment.md) · [Agent guide](AGENTS.md)

## Community

Start with [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md). Report vulnerabilities [privately](SECURITY.md). See [changes](CHANGELOG.md) and the [MIT license](LICENSE).

Thanks to the [Blood contributors](https://github.com/anomalyco/blood) for the compiler, standard library and language guides.
