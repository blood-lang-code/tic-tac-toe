# Tic Tac Toe · Experiment 001

This repository builds a playable static site and records what real application development in Blood requires. Start with [architecture](docs/architecture.md), [engineering notes](INDICES.md) and the [Blood 0.0.25 skill](https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md).

## Boundaries

- Write application logic, views, input handling, styling, tests and application-specific tools in Blood. Use typed elements and style builders. Keep handwritten HTML, CSS, JavaScript and other language fragments out of source strings.
- Keep the game usable on static GitHub Pages at `/tic-tac-toe/`. Keep generated files in `public/` out of Git. Markdown, repository metadata and Actions configuration are for documentation and infrastructure.
- Check the installed APIs with `blood guide std` before adding a dependency. This package currently needs only the standard library. Evaluate any dependency against the language constraint and inspect its host permissions.
- Do not file upstream issues or change the license without the owner's approval. Record a reproducible compiler finding in [INDICES.md](INDICES.md) first.

## What to edit

| File | Invariant |
| --- | --- |
| [engine.blood](engine.blood) | A board is a value. Illegal moves leave it unchanged. No reply follows a terminal move. Preserve the square order used in shared links. |
| [main.blood](main.blood) | Each link leads to a reachable state. A draw preserves the score. Two wins end the match. |
| [web.blood](web.blood) | Escape text and quoted attribute values once. Keep attribute names, URL destinations and styles under generator control. |
| [theme.blood](theme.blood) | Keep focus visible and support narrow screens, keyboard interaction and reduced motion. |

Keep the `ttt` namespace. Use explicit `priv` or `pub`. A method called with dot syntax from a sibling file needs public visibility on both the type and the method in this toolchain. Borrow by default, pass `mut` or `move` explicitly and propagate filesystem failures with `?`. Put deterministic regression tests beside the affected code.

## Before handing off

Use [Blood 0.0.25 and Clang 16+](docs/development.md) from the repository root. Run tests while editing. Finish with the complete sequence.

```sh
blood test --engine native
blood check
blood lint
blood run --release
git diff --check
git diff --cached --check
```

There is no `blood fmt` command in this version. Follow [.editorconfig](.editorconfig) and inspect new files as well as tracked changes. Test the generated page using the [browser checklist](docs/testing.md). Verify the [deployment workflow](docs/deployment.md) for changes to publishing.

Keep pull requests focused. Never commit credentials or move validation code into a privileged job. Update user-facing docs with behavior changes and this guide with workflow changes. Review [INDICES.md](INDICES.md) for significant changes. Record version, evidence, trade-offs and a way to reproduce each new finding. Report failed or untested checks explicitly.
