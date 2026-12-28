# Tic Tac Toe · Blood engineering notes

[Scope](#scope) · [Browser UI](#browser-ui) · [WebAssembly build](#webassembly-build) · [Testing](#testing) · [Game tree](#game-tree) · [Visibility](#visibility) · [Measurements](#measurements) · [Earlier experiments](#earlier-experiments) · [Assessment](#assessment)

## Scope

Blood 0.0.25, store vintage `#e480e909`, Debian 13 x86-64 with Clang and LLD 19.1.7. The game executes in the browser as WebAssembly. A separate native Blood executable generates the host page. See [workspace.blood](workspace.blood), [setup](docs/development.md) and [AGENTS.md](AGENTS.md).

## Browser UI

**Verified · Runtime boundary.** [Blood UI](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/ui) builds the actual view. [ui.web.Surface](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/ui/web/surface.blood) retains a scene, receives events and exports frame data. The [official host](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/ui/web/js/host.js) starts automatically when it finds the surface. Its six JS modules handle loading, input, accessibility, drawing and trap reporting. No custom JavaScript is required. A zero-import Wasm module still needs a browser host.

**Verified · Host contract.** [site/main.blood](site/main.blood) uses the official `html.Buffer`, `html.Attrs` and `html.Style` APIs to generate the page. Keep the IDs `surface`, `back`, `labels` and `access`. Mount the module script after them. Use relative asset URLs and serve over HTTP. The host requests `surface.wasm` from the page directory and the renderer locates `ui.wgsl` beside its module. Copy the original shader and JS with the runtime license. CI compares the copies against the pinned source tree.

**Decision · Input.** [theme.blood](theme.blood) uses real Blood UI buttons with stable keys and readable square names. A Blood canvas draws marks and winning lines. The host maps the buttons to browser accessibility controls. Read `v.width()` and `v.height()` during draw so a resize can rebuild the layout without resetting the game. The official adapter forwards the browser's reduced-motion preference.

**Decision · State.** [main.blood](main.blood) handles messages and holds the board, score, symbol and up to nine previous boards. Each valid human move and its CPU response form one undo step. Undo reverses a win's score exactly once. Restart keeps the score, a draw replays, and two wins end a match. Nothing is stored in the URL or in a database. Reloading or opening a historical page path starts a new match with the defaults. There is no URL-based resume through this host.

## WebAssembly build

**Verified · Recipe.** The [workspace](workspace.blood) pins the compiler. In a multi-package workspace, placing `toolchain` in a member manifest produces a root-only field error. [package.blood](package.blood) declares the official dependencies and exported functions. The upstream [preview wrapper](https://github.com/anomalyco/blood/blob/v0.0.25/tools/ui-preview/frame.blood) provided the basis for [web.blood](web.blood). Preserve the deferred handle restoration and scoped output slices. The normal Wasm build is a library with exported functions, without a CLI entry point.

```sh
mkdir -p public
blood build ttt --emit cdylib --target wasm32 --release -o public/surface.wasm
blood run site --release
```

Set `BLOOD_WASM_LD` to the installed linker when it cannot be found. A successful link alone says nothing about input mapping. The [development guide](docs/development.md) includes the archive verification and test commands.

**Resolved · Ownership.** Lint flagged a 272-byte copyable match model after undo history was added. Removing the explicit Copy derivation kept draw arguments borrowed and the board snapshots copyable. The current game does not need mutable global state.

## Testing

The native suite has 12 tests. Seven exercise rules, search and exhaustive histories, three cover match transitions, one exercises the real web surface, and one checks the generated host. The surface test draws at 320, 390, 820 and 1080 points, checks 19 controls, sends pointer down and up in sixteenths of a point and resizes the active game. It verifies the center move and the CPU response. Browser checks and native surface tests cover different boundaries. See [testing](docs/testing.md).

**Verified · Browser checks.** In the [first Wasm deployment](https://github.com/blood-lang-code/tic-tac-toe/actions/runs/52361391582), keyboard input completed a local draw and a double diagonal. In solo mode, Undo restored the prior score and the CPU response was included in each turn. Resizing a Medium match from 390 to 320 CSS pixels kept the board. A desktop caption lost its last letter in the browser when sized to its measured text. Give the label the full available row with `v.text_box` when the host font and headless measurements can differ.

Blood 0.0.25 exposes `--guard`, `--asan` and `--ubsan` for native tests. No standalone formatting or coverage command was found. The earlier native generator's sanitizer results do not establish Wasm safety. Keep gameplay enumeration separate from line coverage.

## Game tree

**Verified · Rules.** Two nine-bit masks fit in a single key, `x * 512 + o`. Bit zero is the top-left square. Breadth-first traversal with a set of keys visits each position once. The local graph contains 5,478 positions and 16,167 legal moves. Its terminal positions comprise 626 X wins, 316 O wins and 16 draws.

**Verified · Opponents.** The table counts distinct visible boards from each opening, including the opening itself. Each edge is one legal human selection followed by a computer reply when play continues. Human wins count terminal boards, not probabilities.

| Computer | Human | Boards | Edges | Human wins | CPU wins | Draws |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Easy | X | 180 | 337 | 37 | 57 | 3 |
| Easy | O | 60 | 90 | 6 | 32 | 3 |
| Medium | X | 219 | 369 | 5 | 104 | 11 |
| Medium | O | 67 | 94 | 2 | 40 | 4 |
| Unbeatable | X | 233 | 376 | 0 | 119 | 12 |
| Unbeatable | O | 64 | 90 | 0 | 39 | 6 |

Reproduce the traversal with `positions` in [engine.blood](engine.blood). For each nonterminal board, enumerate its nine single-bit masks and follow every open square with `advance`. The test checks that each reply adds a legal mark and each destination belongs to the graph. The independent coordinate test in the same file counted complete histories without deduplication. Against Unbeatable, human X had 368 losses and 153 draws. Human O had 82 losses and 10 draws. Neither had a winning path.

**Gotcha · Difficulty.** Medium takes immediate wins and blocks direct threats. Center and corner openings left no way for human O to win under this move order. A top-middle opening allows a fork. Easy can miss blocks. Unbeatable uses memoized negamax, a form of minimax. Scoring by the absolute move number keeps cached evaluations valid across openings.

**Regression · Terminal moves.** An empty square can remain on a won board. Check occupancy and game completion separately. Disable occupied and terminal cells in the UI and validate again in the reducer. Union all winning masks so a last move can complete both diagonals.

## Visibility

**Verified · Blood 0.0.25.** Splitting a file introduced a `no method .cross` diagnostic. In four scratch packages with two files in the same namespace, the sibling test called `b.cross()`. Only a public `Board` with a public `Board.cross` accepted the dot call. Private fields and bare private helper functions worked in sibling files. Test from the caller's file before changing imports or rewriting the method.

## Measurements

One local release build with Blood 0.0.25 produced the following sizes. Count bytes using `wc -c` and compare local compression with `gzip -nc public/surface.wasm | wc -c`. Transfer sizes and startup latency depend on the host, cache and device.

| Artifact | Bytes on disk |
| --- | ---: |
| Generated entry document | 1,737 |
| Game and Blood UI in surface.wasm | 865,619 |
| Original six JavaScript modules combined | 145,155 |
| Local gzip of surface.wasm | 312,010 |

The earlier generator produced 28,807,503 bytes of precomputed pages including a 6,202,091-byte local-play document. It had a smaller 215,328-byte default Easy page. The new game pays a shared Wasm startup cost and computes moves on demand. Old filenames remain small aliases. Avoid comparing the full deployment size with a single network request.

## Earlier experiments

The [previous Pages build](https://github.com/blood-lang-code/tic-tac-toe/pull/1) had a stricter zero-JavaScript requirement. Its generator enumerated reachable boards, rendered links and used URL fragments to select a position. That design was useful for testing the rules. The requirement now allows the browser runtime supplied by Blood.

**Verified · Compiler.** In a scratch package with a declared entry, compile a namespace containing `pub fn main() -> u8 { 0 }`.

| Probe | Observed output |
| --- | --- |
| `blood build --target wasm32 --emit ir -o wasm.ll` | A directory named `wasm.ll` containing 27 LLVM IR shards |
| `blood build --target wasm32 -o hello.wasm` | 99-byte module |
| `blood build --target wasm32-wasi -o hello-wasi.wasm` | 112-byte module |

The first link needed `BLOOD_WASM_LD` set to the installed Wasm linker. These sizes measure only the empty probe. See [target profiles](https://github.com/anomalyco/blood/blob/v0.0.25/compiler/codegen/target_profile.blood#L424-L425) and [target requirements](https://github.com/anomalyco/blood/blob/v0.0.25/docs/targets.md).

**Environment issue · Dependencies.** The [HTML package](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/html) exposes tag builders and `html.Style.set`. A Git certificate error blocked `blood pkg add html` here. That tests package transport only. The current workspace uses a verified source archive instead.

**Verified · Reproducing a dependency issue.** A second probe used the official v0.0.25 source archive in a local workspace. The Blood HTML builder escaped an ampersand, and the native HTTP server served a loopback request with status 200 and a missing route with 404. This narrows the failure above to transport. A working HTTP server still needs a host. See the [server implementation](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/http/server/app_service.blood#L836) and the discussion of [browser event loops](https://github.com/anomalyco/blood/issues/9066).

## Assessment

The browser experiment demonstrates live input, in-memory match state, minimax and responsive canvas rendering with Blood's official UI. The engine, surface wrapper and test approach are reusable. Check the host contract first on a new compiler version. The next useful measurements are cold startup and interactive latency on physical low-memory phones. Persistent multiplayer and networked gameplay remain outside this experiment.
