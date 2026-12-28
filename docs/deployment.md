# Deployment and rollback

[Blood Pages](../.github/workflows/pages.yml) builds [the game](https://blood-lang-code.github.io/tic-tac-toe/) from the repository root. In GitHub, the Pages source is **GitHub Actions**.

## What runs

| Event | Result |
| --- | --- |
| Pull request to `main` | Read-only source, documentation, test and build checks. A newer run supersedes the previous run for that pull request. |
| Push to `main` | The same checks, followed by deployment of the tested Pages artifact. |
| Manual run | Adds native guard tests. Selecting `main` also publishes the result. |
| Stable version tag | Checks the tagged revision and calls the [release workflow](../.github/workflows/release.yml). The live site stays on `main`. |

The build verifies the pinned Linux archive digest and compiler version. In parallel, the repository job checks allowed file types, whitespace and local Markdown links. Only successful runs of both jobs can publish. CI verifies both archive digests, builds the Wasm module and generates its host. It compares the six shipped JS files and shader with upstream originals. Deployment checks both the public URL and the Wasm URL. Follow up with the [browser checks](testing.md) to verify actual gameplay.

## Roll back

Find the last working commit in the [workflow history](https://github.com/blood-lang-code/tic-tac-toe/actions/workflows/pages.yml). Revert the faulty change in a new pull request, including any associated manifest or workflow edits. Merge the tested revert to `main`. Keep the host and Wasm artifacts from the same build. Check the resulting deployment URL, start a fresh game and replay the failing move. Keep the history and any existing release tags intact.

## Release a reviewed build

A pushed tag of the form `vMAJOR.MINOR.PATCH` triggers publication. Create one only when the tagged revision is ready to ship. Use nonnegative integers without leading zeros. The release job normalizes file metadata, packages the tested static site, computes a SHA-256 checksum, requests a GitHub attestation and publishes generated notes with the archive.

To check a downloaded release, put `tic-tac-toe.tar.gz` and `SHA256SUMS` together and run `sha256sum -c SHA256SUMS`. Verify the checksum before extracting. The archive contains the site at its root, so extract it into a dedicated directory.
