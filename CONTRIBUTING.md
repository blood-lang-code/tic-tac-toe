# Contributing to Tic Tac Toe

## Start with a small change

Open a [bug report or feature request](https://github.com/blood-lang-code/tic-tac-toe/issues/new/choose). For a bug, include the starting position, moves, mode, symbol and expected outcome. For a feature, explain who it helps and one way to verify it. Please [report vulnerabilities privately](SECURITY.md).

Fork the repository, branch from the current `main` and name the branch for the change, such as `fix/double-diagonal`. Keep each commit focused. Use a Conventional Commit title such as `fix: highlight both winning diagonals`. Open a pull request against `main` and link the issue where applicable.

## Set up Blood

Follow the [development guide](docs/development.md) to install Blood 0.0.25, Clang, wasm-ld and the pinned source packages. [workspace.blood](workspace.blood) selects the compiler and packages.

| File | Responsibility |
| --- | --- |
| [engine.blood](engine.blood) | Board rules, minimax and independent outcome tests |
| [main.blood](main.blood) | Match model, messages, scoring and undo |
| [theme.blood](theme.blood) | Blood UI controls, drawing, motion and surface tests |
| [web.blood](web.blood) | WebAssembly exports for the official browser runtime |
| [site/main.blood](site/main.blood) | Typed host document, original runtime assets and licenses |

Write all application logic, UI, tests and tooling in Blood. Use the upstream UI and HTML packages. Do not add custom JavaScript, inline event handlers, markup templates, stylesheets or a framework. Only unmodified Blood browser modules and the official shader are permitted. Leave `pkg/` and `public/` out of commits.

Use explicit `pub` or `priv`, preserve the existing namespace, handle fallible I/O explicitly and keep board transitions deterministic. Follow the [versioned Blood guide for agents](https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md). Blood 0.0.25 has no standalone formatting command. Match the surrounding style and check whitespace before submission.

## Verify the change

Add a small regression test beside the behavior you changed. Include one failing example that would have caught the original defect. For AI changes, keep exhaustive checks for both human symbols. From the repository root, run these commands.

```sh
blood test --engine native engine.blood main.blood theme.blood web.blood site/main.blood
blood check engine.blood main.blood theme.blood web.blood site/main.blood
blood lint engine.blood main.blood theme.blood web.blood site/main.blood
mkdir -p public
blood build ttt --emit cdylib --target wasm32 --release -o public/surface.wasm
blood run site --release
```

Serve `public/` over HTTP and follow the [browser checklist](docs/testing.md). Check the deployed subpath, both symbols and phone layouts. Include screenshots for UI changes.

## Ready for review

The change is ready when the local checks and CI pass, the issue has a reproducible fix and the documentation matches the behavior. Update the README for user-visible changes. Review [INDICES.md](INDICES.md) for every substantial change. Add a short, versioned observation when you discover a Blood limitation, workaround, design trade-off or measurement. Include how another contributor can reproduce it.
