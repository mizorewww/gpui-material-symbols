# Maintenance

## Validation

```sh
python3 scripts/sync_assets.py --verify     # local checksums and coverage; no network
cargo fmt --all -- --check
cargo test --no-default-features --features embed-assets  # catalog, every variant, raster parity
cargo test --no-default-features            # assets supplied at runtime
cargo test --no-default-features --features outlined --lib  # one style embedded, others supplied
cargo test --test integration               # Longbridge GPUI Kit slots and assets
cargo check --features showcase --example showcase
cargo test --manifest-path browser/Cargo.toml --bin material_symbols
cargo clippy --workspace --all-targets -- -D warnings
cargo clippy --manifest-path browser/Cargo.toml --all-targets -- -D warnings
cargo test --workspace
```

`browser/` and `web/` are workspaces of their own, each with its own Cargo.lock: they
follow the published gpui-kit-material, which can lag a Kit release the root already
supports, and one Cargo graph cannot hold two Kit releases (`gpui-kit-assets` declares a
`links` key).

The workspace patches `gpui-kit` to gpui-kit-material's vendored copy (a
pinned Git revision) for the browser and web consumers. The published library
must also build without it; [CI](../.github/workflows/ci.yml)'s `unpatched` job checks that from a consumer crate
outside the workspace, as in [Publishing](#publishing).

The catalog tests check the complete name union, all three fonts' axes, four
axis sets for every variable symbol (51,648 SVG generations), all 27,720
supplemental SVG variants, real geometry changes, coordinates, invalid input
and asset-source composition. Record actual results in
[validation.md](validation.md).

## Updating Longbridge GPUI Kit

The library depends on `gpui-kit` 1.0 from crates.io (locked and tested at 1.2.0); the browser and web
consumers depend on crates.io `gpui-kit` 1.0 and `gpui-kit-material` 0.7, and
on this checkout's Symbols (on the published Symbols of Material's Kit whenever
gpui-kit-material lags the root's Kit). In
this workspace crates.io `gpui-kit` is patched to `vendor/gpui-kit` of
gpui-kit-material at a pinned revision: the same published source with a
manifest that keeps WebAssembly single-threaded, so `scripts/build-web.sh`
builds on stable. Move that revision together with the Kit version; the
vendored copy must keep the version crates.io resolves for the patch to apply.
Drop the patch once published Kit builds its web platform single-threaded by
default. A new
Kit minor release (such as 0.10 → 0.11) or major release (0.13 → 1.0) is a breaking
dependency change and needs a new minor release of this crate. A 1.x minor release
(such as 1.0 → 1.2) is compatible under Cargo's rules: the requirement stays at 1.0, the
lock file moves, and this crate takes a patch release. From Kit 1.0 the default
backend is official `gpui` 0.3 rather than `gpui-pre`.

Inspect the Kit APIs this crate uses (`IconNamed`, `component::Icon`, `assets`,
`application`, `init`, `open_window`), then run the validation commands and
rebuild the showcase. Neither the root nor the consumers declare a GPUI package of
their own; the backend comes from Kit (official `gpui` 0.3 on Kit 1.0, for the root and
the consumers alike). Keep each workspace's `[profile.dev.package.*]` entry
naming that backend. The root symbols library must not depend
on `gpui-kit-material`: Material itself consumes this library.

## Updating Google assets

Pin a full commit SHA. Sync the fonts first, then extract the SVG-only
variants from the same commit:

```sh
SHA=<full-40-character-commit-sha>
python3 scripts/sync_assets.py --revision "$SHA"

git init .research/material-design-icons
git -C .research/material-design-icons fetch --depth 1 --filter=blob:none \
  https://github.com/google/material-design-icons "$SHA"
python3 scripts/sync_supplemental.py .research/material-design-icons

python3 scripts/sync_assets.py --verify
cargo test --no-default-features --features embed-assets
```

The extractor reads Git objects directly, so the millions of SVG files are
never checked out. With the blob-less fetch above, `git cat-file` downloads
the roughly 18,000 needed SVG blobs on demand, one request at a time; expect
this step to take a while. `--verify` fails until both scripts have run for the same
revision. The scripts write the fonts and the SVG pack into their data crates
under `crates/`, Google's `LICENSE` next to them, and the other files into
`assets/`; `assets/manifest.json` records every file's SHA-256 and the data
files' sizes, which `build.rs` compiles in for `Asset::provide`. Review the
manifest, the coverage counts and the snapshot counts in `tests/catalog.rs`
before committing. New asset bytes need new versions of the data crates and
of this crate, whose dependencies on them are exact (`=x.y.z`). Cargo builds never run these
scripts or touch the network for assets.

## Browser catalog metadata

`browser/src/assets/catalog.tsv` holds categories, tags and
popularity from Google Fonts' live metadata endpoint, which is not pinned:

```sh
python3 scripts/update-symbol-catalog.py
```

## Screenshots

```sh
cargo run --manifest-path browser/Cargo.toml \
  --bin material_symbols -- --capture target/captures
cargo run --features showcase-capture --example showcase -- \
  --capture docs/screenshots/showcase.png
```

Copy the browser captures to `docs/screenshots/material-symbols-*.png`. Both
use GPUI's native headless renderer; on macOS this needs a Metal device.

## Publishing

Five crates are published: the four dependency-free data crates in `crates/`
(`gpui-material-symbols-outlined`, `-rounded`, `-sharp`, `-supplemental`,
each below crates.io's 10 MB compressed limit) and the root
`gpui-material-symbols`, which depends on them optionally at exact versions.
`browser` and `web` are `publish = false`.

```sh
for c in outlined rounded sharp supplemental; do
  cargo publish --dry-run -p gpui-material-symbols-$c
done
cargo package -p gpui-material-symbols --no-verify --list  # no docs/ or screenshots
```

Publish the data crates first, wait until each appears in the index, then
`cargo publish -p gpui-material-symbols` (its verification build resolves
the data crates from crates.io) and tag `vX.Y.Z`. Afterwards, build a scratch
consumer outside this workspace that depends on the published version with no
patches.

## CI

[.github/workflows/ci.yml](../.github/workflows/ci.yml) runs on every push to `main` and
every pull request.

New `gpui-kit` releases are ported and published automatically. `.github/workflows/renovate.yml`
runs Renovate hourly with the maintainer's token; it opens `renovate/gpui-kit` for a Kit
release and `renovate/gpui-kit-material` when the browser and web consumers' Material
release moves. `upstream-port.yml` has Claude Code port the branch
([.github/upstream-port.md](../.github/upstream-port.md)) and labels it `port-ready` when its
checks pass. Once CI is green, `upstream-land.yml` merges it and, for a Kit release, tags
`vX.Y.Z`; `release.yml` then publishes the crates whose version is new with the
`CARGO_REGISTRY_TOKEN` secret, makes a GitHub release and starts gpui-kit-material's port of
the same Kit.

New issues get an automated first reply, and pull requests an automated review, under the
maintainer's account (`MAINTAINER_TOKEN`). A contributor's pull request is closed when it is
not needed, and otherwise finished by us and merged once CI passes. Changes under `.github/`
are never merged automatically.
