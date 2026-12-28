# Experiment 001 · Blood engineering notes

[Scope](#scope) · [Browser targets](#browser-targets) · [Static rendering](#static-rendering) · [Game tree](#game-tree) · [Visibility](#visibility) · [Development](#development) · [Output size](#output-size) · [Assessment](#assessment)

## Scope

Verified 28 December 2026 with Blood 0.0.25, store vintage `#e480e909`, on Debian 13 x86-64 with Clang and LLD 19.1.7. The game builds natively. Separate, minimal programs tested the two WebAssembly targets. See the [pinned manifest](package.blood) and [agent guide](AGENTS.md).

## Browser targets

**Verified · Compiler.** In a scratch package with a declared entry, compile a namespace containing `pub fn main() -> u8 { 0 }`.

| Probe | Observed output |
| --- | --- |
| `blood build --target wasm32 --emit ir -o wasm.ll` | A directory named `wasm.ll` containing 27 LLVM IR shards |
| `blood build --target wasm32 -o hello.wasm` | 99-byte module |
| `blood build --target wasm32-wasi -o hello-wasi.wasm` | 112-byte module |

The first link needed `BLOOD_WASM_LD` set to the installed Wasm linker. These sizes measure only the empty probe. See [target profiles](https://github.com/anomalyco/blood/blob/v0.0.25/compiler/codegen/target_profile.blood#L424-L425) and [target requirements](https://github.com/anomalyco/blood/blob/v0.0.25/docs/targets.md).

**Open · Browser integration.** Blood's [web surface](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/ui/web/surface.blood) exposes frames and inputs. The documented [browser host](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/ui/web/js/host.js#L894) uses JavaScript. A successful Wasm link alone does not supply browser input, drawing or module startup. A Blood-native browser host or compiler-generated host would make this worth revisiting. A [native HTTP service](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/http/README.md#L115) would require a server outside GitHub Pages.

## Static rendering

**Design decision · UI.** [The generator](main.blood) precomputes moves with [the engine](engine.blood). [Typed elements](web.blood) and [style rules](theme.blood) serialize browser documents. The browser follows ordinary links and displays the targeted board. There are no embedded page templates or executable browser scripts.

A match ends at two wins. A draw replays the current round. The four starting score pairs, 0–0, 1–0, 0–1 and 1–1, combine with local play and six solo configurations to produce 28 pages. Each fragment identifies a board. Back can undo a move and a URL can share the position. The cost is repeated markup for each score pair. Count the reachable states before applying this approach to a larger game.

**Environment issue · Dependencies.** The [HTML package](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/html) exposes tag builders and `html.Style.set`. A Git certificate error blocked `blood pkg add html` here. That tests package transport only. Retest with a working trust chain before drawing conclusions about the package.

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

**Regression · Rendering.** An empty square can remain on a won board. `b.open(square)` checks occupancy and mask validity. Also check `!b.over()` before emitting a move. `play` and `advance` return the original board on invalid input. Union all completed line masks so a final double diagonal highlights five cells.

## Visibility

**Verified · Blood 0.0.25.** Splitting a file introduced a `no method .cross` diagnostic. In four scratch packages with two files in the same namespace, the sibling test called `b.cross()`. Only a public `Board` with a public `Board.cross` accepted the dot call. Private fields and bare private helper functions worked in sibling files. Test from the caller's file before changing imports or rewriting the method.

## Development

**Verified · Tooling.** Six initial engine tests passed under both `blood test --engine native` and `blood test --engine vm`. Run `blood check` and `blood lint` as well. Tests can miss unused entry points. Version 0.0.25 has no implemented formatter or coverage command in this workflow. State enumeration describes gameplay coverage only.

For an unfamiliar API, consult the [versioned skill](https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md), then verify signatures locally with `blood guide std`. Keep mutating arguments explicit, as in `advance(b, square, mode, mut memo)`. A copyable board isolates branches while the shared map reuses scores.

**Verified · Reproducing a dependency issue.** A second probe used the official v0.0.25 source archive in a local workspace. The Blood HTML builder escaped an ampersand, and the native HTTP server served a loopback request with status 200 and a missing route with 404. This narrows the failure above to transport. A working HTTP server still needs a host. See the [server implementation](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/http/server/app_service.blood#L836) and the discussion of [browser event loops](https://github.com/anomalyco/blood/issues/9066).

**Resolved · Ownership and lint.** The compiler warned that four adjacent strings in the page builder could be swapped. Grouping metadata into `PageInfo` made the calls clearer. Passing `intro` into that struct moved it and caused `use_after_move` when the homepage rendered the same text. The fix was to clone at that ownership boundary. Use the diagnostic's original move location to decide whether a borrow or copy fits.

**Verified · Checks.** The ten game tests passed with native guard checks and in an isolated Clang 19 build with the undefined behavior sanitizer. The three index tests also passed under UBSan. A separate Blood audit walked the 28 documents and resolved 89,544 in-page links and 31,056 relative links across 25,204 board instances. These counts include repeated boards under different scores. An ASan probe ran into LeakSanitizer sandbox restrictions, so no ASan result is claimed.

## Output size

One warm run of the compiled generator on the Linux host above took 0.371 seconds of wall time to write 28 files over an existing output directory. The release executable was 387,480 bytes. Its output matched a second generation with `blood run --release` byte for byte, checked with SHA-256. The time excludes compilation, network transfer and browser rendering.

| Artifact | Bytes on disk | Bytes with local gzip |
| --- | ---: | ---: |
| Easy, human X | 215,328 | 8,914 |
| Local two-player | 6,202,091 | 176,963 |
| All 28 pages | 28,807,503 | Not measured |

Sizes come from byte counts of the files and the output of `gzip -nc`. Actual transfer size depends on the host. The large local DOM is the main cost. For a larger game, measure parsing on low-memory phones and split positions into smaller documents before scaling this design.


## Assessment

This experiment supports using Blood for deterministic game logic, exhaustive tests and static generation on Pages. It leaves real-time input, persistent multiplayer state and larger browser workloads unproven. For the next experiment, verify the browser host and budget generated states before designing the UI.

Update this file when changing the compiler pin, rules, move order, rendering strategy or verification results. Preserve dates and distinguish observed errors from untested possibilities.
