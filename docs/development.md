# Build the WebAssembly game

Use the [Blood 0.0.25 release](https://github.com/anomalyco/blood/releases/tag/v0.0.25) and its matching standard library. Install Clang with WebAssembly support and the LLVM linker `wasm-ld`. Linux x86-64 with Clang and LLD 19.1.7 was used locally. Check `blood --version`, `clang --version` and `wasm-ld --version`.

## Stage verified dependencies

Use Bash, curl, GNU tar and sha256sum from a clean checkout. Stop if verification fails. The [workspace](../workspace.blood) needs the packages below at the indicated paths. The two archives for compiler and source have different digests. CI pins both in [pages.yml](../.github/workflows/pages.yml).

```bash
set -e
curl -fsSL https://github.com/anomalyco/blood/archive/refs/tags/v0.0.25.tar.gz -o /tmp/blood-ui.tar.gz
echo '26bbe6ab2fc277aca02817b9020e592d89e1af0b32552dfbc6a0aa7e460205ca  /tmp/blood-ui.tar.gz' | sha256sum -c -
tar -xzf /tmp/blood-ui.tar.gz --strip-components=1 blood-0.0.25/pkg/{ui,abi,color,gpu,html,motion,verify}
tar -xOf /tmp/blood-ui.tar.gz blood-0.0.25/LICENSE > pkg/BLOOD-LICENSE
export BLOOD_WASM_LD="$(command -v wasm-ld)"
```

Keep the source tree untouched. An upgrade should start with a clean dependency directory. Update the workspace version, archive digests, agent instructions and [engineering notes](../INDICES.md) together.

## Build and test

Run from the repository root. The explicit paths limit checks to this application's sources, including the host generator. An unqualified workspace test can select tests from the upstream UI packages as well.

```sh
blood test --engine native engine.blood main.blood theme.blood web.blood site/main.blood
blood check engine.blood main.blood theme.blood web.blood site/main.blood
blood lint engine.blood main.blood theme.blood web.blood site/main.blood
mkdir -p public
blood build ttt --emit cdylib --target wasm32 --release -o public/surface.wasm
blood run site --release
```

The final command checks the module header, copies the six upstream browser modules, shader and licenses, and generates the host document with Blood. Serve `public/` with a local static HTTP server and open its root URL. The runtime fetches `surface.wasm` relative to the page, so opening a file directly from disk can fail. Use the [browser checklist](testing.md).

## Changes

Use four spaces in Blood, two in workflow YAML and LF line endings. Blood 0.0.25 has no standalone formatter. Run `git diff --check` and `git diff --cached --check`. Keep the downloaded `pkg/` and generated `public/` directories out of source control.
