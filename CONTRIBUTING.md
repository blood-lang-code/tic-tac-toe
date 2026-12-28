# Contributing to Tic Tac Toe

## Start with a small change

Open a [bug report or feature request](https://github.com/blood-lang-code/tic-tac-toe/issues/new/choose). For a bug, include the starting position, moves, mode, symbol and expected outcome. For a feature, explain who it helps and one way to verify it. Please [report vulnerabilities privately](SECURITY.md).

Fork the repository, branch from the current `main` and name the branch for the change, such as `fix/double-diagonal`. Keep each commit focused. Use a Conventional Commit title such as `fix: highlight both winning diagonals`. Open a pull request against `main` and link the issue where applicable.

## Set up Blood

Follow the [official installation guide](https://github.com/anomalyco/blood/tree/v0.0.25#readme) for your platform and use Blood 0.0.25 with Clang 16 or newer. The [package manifest](package.blood) pins this compiler. Check `blood --version` and `clang --version` before starting. There are no application dependencies to install.

| File | Responsibility |
| --- | --- |
| [engine.blood](engine.blood) | Board legality, wins, move selection and search |
| [main.blood](main.blood) | Views, game links and match scoring |
| [web.blood](web.blood) | Document serialization |
| [theme.blood](theme.blood) | Visual rules and responsive layout |

Use Blood for all application logic, UI, tests and application tooling. Build views with typed elements and styles. Do not paste markup, stylesheets or scripts into source strings. Keep CI limited to invoking tools and publishing artifacts. Exclude generated files in `public/` from commits.

Use explicit `pub` or `priv`, preserve the existing namespace, handle fallible I/O explicitly and keep board transitions deterministic. Follow the [versioned Blood guide for agents](https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md). Blood 0.0.25 has no standalone formatting command. Match the surrounding style and check whitespace before submission.

## Verify the change

Add a small regression test beside the behavior you changed. Include one failing example that would have caught the original defect. For AI changes, keep exhaustive checks for both human symbols. From the repository root, run these commands.

```sh
blood test --engine native
blood check
blood lint
blood run --release
```

Open `public/index.html`. Exercise the affected modes, play a round to completion, check the next round and reset the score. For UI changes, verify keyboard navigation and a narrow touch layout, then attach screenshots to the pull request. Check that links still work under `/tic-tac-toe/`.

## Ready for review

The change is ready when the local checks and CI pass, the issue has a reproducible fix and the documentation matches the behavior. Update the README for user-visible changes. Review [INDICES.md](INDICES.md) for every substantial change. Add a short, versioned observation when you discover a Blood limitation, workaround, design trade-off or measurement. Include how another contributor can reproduce it.
