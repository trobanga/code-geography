# 42. The WASM of the viewer is built, not committed

Status: accepted (2026-11-30)

## Context
`scripts/build-wasm.sh` builds `crates/wasm` into `web/src/lib/wasm`: the JS glue, its types
and the `.wasm` file. These files were in git, so that `pnpm dev` needed no Rust. Two problems
followed:

- Each change in `crates/` added a new `.wasm` file to the history. Git holds 29 versions of
  it: 102 MB unpacked, 25 MB packed.
- The committed WASM could differ from the sources. The `web` job of CI tested the committed
  WASM, and no job compared it with the sources. Only the manual check of the `cut-release`
  skill found a stale WASM, and only before a release.

## Decision
- `web/src/lib/wasm/` is in `.gitignore`. Git holds no generated WASM.
- The `web` job of CI builds the WASM with `scripts/build-wasm.sh` before `pnpm check`. It
  installs the same tools as the `release` job: Rust with the target `wasm32-unknown-unknown`
  and the `wasm-bindgen` CLI at the version of the crate. The steps are copied, not put in a
  composite action: a local run cannot test a composite action, and the `release` job runs only
  on a tag.
- The `release` job builds the WASM again and does not take it from the `web` job.
- A developer runs `cargo fetch --locked` and `scripts/build-wasm.sh` before the first `pnpm`
  command. The README tells the steps. The `cut-release` skill has no check for a stale WASM.

## Consequences
- `pnpm dev`, `pnpm check`, `pnpm test` and `pnpm build` need Rust, clang, jq and the
  correct `wasm-bindgen` CLI. Without the WASM, Vite and `svelte-check` fail on the import of
  `./lib/wasm/cg_wasm.js`. A user who wants only the viewer takes a GitHub release.
- After a change in `crates/`, the developer must build the WASM again. Nothing stops
  `pnpm dev` with an old build.
- The `web` job takes longer: it compiles the indexers for wasm32 with LTO. `rust-cache` keeps
  the dependencies between runs. A tag builds the WASM two times, in `web` and in `release`.
- The 29 old versions stay in the history. Only the growth stops. A rewrite of the history
  is a different decision.
- A checkout that pulls this change loses its WASM files: git deletes them, because they were
  tracked. Run `scripts/build-wasm.sh` after the pull.
