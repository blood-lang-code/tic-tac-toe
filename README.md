# XOXOXO

[Play](https://blood-lang-code.github.io/xoxoxo/) · [All experiments](https://blood-lang-code.github.io/)

Three in a row wins. X moves first. Play [Casual](https://blood-lang-code.github.io/xoxoxo/), challenge [Perfect](https://blood-lang-code.github.io/xoxoxo/perfect.html), or [take turns on one device](https://blood-lang-code.github.io/xoxoxo/local.html). Use Back to undo a move. Send someone the URL to share a position.

## How it works

[Blood](https://github.com/anomalyco/blood) generates every legal position and its moves before deployment. Each square links to the next board in the same document. A URL fragment picks the visible board. In solo play, one click includes the computer’s response. Casual takes available wins and can miss blocks. Perfect searches the game tree with memoized minimax.

The rules, computer opponents, UI generator and tests live in [main.blood](main.blood). The browser receives static HTML, inline vector artwork and styles. There is no JavaScript, server process, account or tracking.

## Build

Use Blood 0.0.25 with Clang 16 or newer. Run `blood test`, `blood check`, `blood lint` and `blood run --release` in this directory. Open `public/index.html` to play offline. The generated files stay out of version control.

The tests cover all 5,478 reachable two-player boards, wins, draws, opponent behavior, move destinations and game-over controls. GitHub Actions repeats the checks before deploying `public/` to Pages on each push to `main`.
