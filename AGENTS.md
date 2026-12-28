# Tic Tac Toe · Blood UI and WebAssembly

This repository owns the game at [Tic Tac Toe](https://blood-lang-code.github.io/tic-tac-toe/). The experiment number belongs on the organization index. Keep it off the game screen.

## Language and runtime

- Write every application change, view, test, generator and game tool in Blood. Use the official [UI library](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/ui), [ui.web](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/ui/web) and [HTML package](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/html).
- Only the six original JavaScript modules shipped with Blood and its upstream shader may accompany the Wasm module. Copy these files unchanged, only from the digest-verified archive. Never add custom JS, event attributes, raw templates, handwritten stylesheets or browser frameworks. Generate the host with Blood's typed builders. Keep gameplay and interaction in Wasm.
- Version 0.0.25 is pinned in [workspace.blood](workspace.blood). Read the [matching Blood skill](https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md). Check actual signatures with `blood guide std` and the pinned source. Keep dependencies in ignored `pkg/` and outputs in ignored `public/`.
- Require owner approval for a license change, upstream issue, new executing runtime or broader permissions. Review the manifest's FFI grants and all exported symbols when upgrading.

## Ownership and invariants

| File | Responsibility |
| --- | --- |
| [engine.blood](engine.blood) | Deterministic moves, win masks, minimax and an independent test oracle. Preserve legal play and exhaustive checks for both symbols. |
| [main.blood](main.blood) | In-memory match model and message handling. Score each win once. Undo removes a human move and its reply together. |
| [theme.blood](theme.blood) | Build controls with stable keys, announce the turn, draw the board and adapt to viewport changes in Blood UI. Keep the surface test in sync. |
| [web.blood](web.blood) | Official surface ABI adapted from Blood's [frame wrapper](https://github.com/anomalyco/blood/blob/v0.0.25/tools/ui-preview/frame.blood). Keep handle restoration and slice lifetimes intact. |
| [site/main.blood](site/main.blood) | Generate the host and copy the verified runtime and license notices. Use relative URLs under the Pages subpath. |

Keep game code in `ttt` and host generation in `site`. Use explicit visibility, borrow by default, pass `mut` and `move` explicitly and propagate fallible I/O with `?`. Avoid copying the match model. Draw from state and handle mutations in the reducer. Keep each regression test beside its implementation.

## Verify before merge

Follow [setup](docs/development.md) for Blood, Clang, wasm-ld and the official source archive. From the repository root run the following commands.

```sh
blood test --engine native engine.blood main.blood theme.blood web.blood site/main.blood
blood check engine.blood main.blood theme.blood web.blood site/main.blood
blood lint engine.blood main.blood theme.blood web.blood site/main.blood
mkdir -p public
blood build ttt --emit cdylib --target wasm32 --release -o public/surface.wasm
blood run site --release
git diff --check
git diff --cached --check
```

Blood 0.0.25 has no standalone formatter. Follow [.editorconfig](.editorconfig). Serve the contents of `public/` over HTTP or HTTPS. Use the [browser checklist](docs/testing.md) to verify the actual module on desktop and at phone width, including keyboard, resize, reset, undo and both symbols. A successful link alone cannot verify the browser host.

Review [INDICES.md](INDICES.md) for every substantial change. Record verified behavior, exact versions, reproduction steps and limits. Update contributor instructions and CI together. Keep PR jobs read-only, check source integrity and publish only tested main builds to Pages. Never include credentials or generated dependencies in commits. Report untested cases explicitly.
