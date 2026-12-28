# Project identity and compatibility

This repository implements Google Material Symbols for **Longbridge GPUI Kit**:
https://github.com/longbridge/gpui-kit.

- The published root library depends on `gpui-kit` from crates.io (1.0; locked and
  tested at 1.2.0) and must build without any `[patch]`; commit Cargo.lock. The `browser` and `web`
  consumers (`publish = false`) use crates.io `gpui-kit-material` 0.7 and
  `gpui-kit` 1.2. Each is a Cargo workspace of its own with its own
  Cargo.lock, so the root can move to a new Kit before Material does (one graph
  cannot hold two Kit releases). They normally use this checkout's Symbols
  (patched over the crates.io copy Material requires); while Material lags the
  root's Kit they use the published Symbols of Material's Kit instead. They patch `gpui-kit` to
  gpui-kit-material's vendored 1.2.0 at a pinned revision, which keeps WASM single-threaded so the
  web build stays on stable.
- The fonts and SVG pack live in the dependency-free data crates under
  `crates/` (crates.io limits each package to 10 MB compressed); keep each
  file in one place and its size and SHA-256 in `assets/manifest.json`.
- Import the public `gpui_kit` facade and its `component` / `assets` modules.
- Let Kit choose its matching GPUI backend; do not add a competing GPUI package.
- Implement `IconNamed` for symbols and configured icons so standard Kit icon slots work.
- The `showcase` example uses Kit's `application`, `init`, `open_window`, and theme.
- The `material_symbols` consumer belongs to the independent `browser` workspace
  in this repository and uses the `gpui-kit-material` components
  and its matching GPUI backend. Reusable Material controls belong in that
  sibling, never the browser itself. Keep consumer dependencies in `browser`
  or `web`, separate from the root library and its default Kit adapter.
- Dependency direction is consumer → Material → symbols. The root symbols
  library must not depend on Material or its consumer packages. The
  `material-browser` feature belongs only to `gpui-material-symbols-browser`;
  run it with `cargo run --manifest-path browser/Cargo.toml --bin material_symbols`.
- On a Kit update, inspect the APIs used, run integration tests and rebuild the showcase.
- Do not substitute a similarly named repository or reuse its compatibility results.

Preserve the complete Google snapshot union: variable-font names plus SVG-only
names, all three styles and every official supplemental variant. Record source
commits/checksums, explicit variation limits, and actual validation results.
Keep changes in focused atomic commits.
