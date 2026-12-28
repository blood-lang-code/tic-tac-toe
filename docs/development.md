# Development

## Toolchain

Use the [Blood 0.0.25 release](https://github.com/anomalyco/blood/releases/tag/v0.0.25) for your host and follow the [official setup instructions](https://github.com/anomalyco/blood/tree/v0.0.25#readme). Keep the compiler and its precompiled `std-store` together. Install Clang 16 or newer. The verified Linux environment used x86-64 and Clang 19.1.7. The game needs no WebAssembly linker or package download.

Check `blood --version` and `clang --version` from the package root. If Blood tries to download a different compiler, compare the active version with the [manifest](../package.blood). The compiler release and the application version are separate.

## First change

Run the following commands from the repository root.

```sh
blood test --engine native
blood check
blood lint
blood run --release
```

Open `public/index.html` in a browser. After editing a Blood file, run the tests again. Regenerate the site and refresh the browser to see the new output. A unit test may pass while an unused entry point is broken, so include the full check and release build before sending a change.

For a rules change, start in [engine.blood](../engine.blood) and use the [testing guide](testing.md). For a rendering change, trace a link through the [view](../main.blood), [serializer](../web.blood) and [theme](../theme.blood).

## Keeping changes reviewable

Use four spaces in Blood, two in workflow YAML and LF line endings. Follow [.editorconfig](../.editorconfig). Blood 0.0.25 has no standalone formatter. Run `git diff --check` for unstaged edits and `git diff --cached --check` after staging new files. Leave generated pages out of commits.

When upgrading Blood, check the release archive digest, update the package pin and the [CI workflow](../.github/workflows/pages.yml) together, then rerun the checks and record any changed behavior in [INDICES.md](../INDICES.md).
