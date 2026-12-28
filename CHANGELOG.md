# Changelog

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and uses [Semantic Versioning](https://semver.org/) for tagged releases.

## Unreleased

### Added

- Easy, Medium and Unbeatable opponents, either human symbol and a first-to-two scoreboard.
- Keyboard play, a reduced-motion option through the browser and animated winning lines.
- Independent tests for every local history and every human continuation against Unbeatable.
- Blood engineering notes, contributor guidance, private vulnerability reporting and release automation.

### Changed

- Renamed XOXOXO to Tic Tac Toe and moved the game to `/tic-tac-toe/`.
- Moved the board, scoring and CPU to Blood UI and WebAssembly. Shipped only the official Blood browser runtime. Removed the experiment label from the game screen.
- Added in-game Undo. Old page URLs open a fresh match. Browser history no longer tracks turns.
- Separated pull request checks from publishing. Only a successful build on the main branch can update the live game.
