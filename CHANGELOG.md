# Changelog

All notable changes to `gpui-material-symbols` and its data crates are
recorded here. The project follows [Semantic Versioning](https://semver.org/).

## 0.6.1 — 2026-12-28

- Longbridge GPUI Kit 1.2: built and tested against `gpui-kit` 1.2.0 (GPUI
  Fast 0.1.25; official `gpui` stays at 0.3.0). Kit 1.2 is compatible with
  1.0 under Cargo's rules, so the `gpui-kit` requirement stays at 1.0 and
  applications on Kit 1.0 or 1.1 are not forced to upgrade. No source
  changes were needed; the catalog, assets and the crate's own API are
  unchanged; the data crates stay at 0.1.0.

## 0.6.0 — 2026-12-15

- Longbridge GPUI Kit 1.0: the `gpui-kit` feature now depends on `gpui-kit`
  1.0 from crates.io (previously 0.13), a breaking change for applications
  that share Kit types with this crate. Kit 1.0 replaces the `gpui-pre`
  backend with official `gpui` 0.3.0, so `gpui_material_symbols::kit`
  re-exports the official GPUI types. No source changes were needed; the
  catalog, assets and the crate's own API are unchanged; the data crates stay
  at 0.1.0.

## 0.5.0 — 2026-12-07

- Longbridge GPUI Kit 0.13: the `gpui-kit` feature now depends on `gpui-kit`
  0.13 from crates.io (previously 0.12), a breaking change for applications
  that share Kit types with this crate. Kit 0.13 moves to gpui-pre 0.3.16,
  whose `open_window` is asynchronous; the `showcase` example now detaches the
  returned task. The catalog, assets and the crate's own API are unchanged;
  the data crates stay at 0.1.0.

## 0.4.0 — 2026-11-30

- Longbridge GPUI Kit 0.12: the `gpui-kit` feature now depends on `gpui-kit`
  0.12 from crates.io (previously 0.11), a breaking change for applications
  that share Kit types with this crate. The crate keeps Kit's default
  features, so the `gpui-pre` engine that 0.12 made a default feature stays
  enabled. The catalog, assets and the crate's own API are unchanged; the
  data crates stay at 0.1.0.

## 0.3.0 — 2026-11-23

- Longbridge GPUI Kit 0.11: the `gpui-kit` feature now depends on `gpui-kit`
  0.11 from crates.io (previously 0.10), a breaking change for applications
  that share Kit types with this crate. The catalog, assets and the crate's
  own API are unchanged; the data crates stay at 0.1.0.

## 0.2.0 — 2026-11-18

- Longbridge GPUI Kit 0.10: the `gpui-kit` feature now depends on `gpui-kit`
  0.10 from crates.io (previously 0.9), a breaking change for applications
  that share Kit types with this crate. The catalog, assets and the crate's
  own API are unchanged; the data crates stay at 0.1.0.
- `rust-version` 1.98, the oldest Rust that builds the library with `gpui-kit`
  0.9 (its macOS backend calls `Option::map_or_default`).

## 0.1.0 — 2026-11-07

First release on crates.io.

- The complete Google Material Symbols snapshot at
  `google/material-design-icons` commit `10ecc14790612ca8fd164e3f4ffe9c16fc50d5b7`:
  4,359 names (4,304 variable-font symbols and 55 SVG-only symbols with
  27,720 official variants) in the Outlined, Rounded and Sharp styles.
- `Symbol` constants and name lookup; `Icon` with style and the continuous
  FILL, wght, GRAD and opsz axes; SVG output with no system font registration.
- Longbridge GPUI Kit integration (`gpui-kit` feature, default) for
  `gpui-kit` 0.9 from crates.io: the `MaterialSymbols` asset source, `IconNamed`
  for `Symbol` and `Icon`, and `Icon::component`, `Icon::embedded` and
  `Icon::svg`.
- The fonts and the SVG pack are split into four dependency-free data crates,
  `gpui-material-symbols-outlined`, `-rounded`, `-sharp` and `-supplemental`,
  to fit crates.io's package size limit. The `outlined`, `rounded`, `sharp`
  and `supplemental` features embed them one by one; the default
  `embed-assets` feature enables all four. Any asset that is not embedded can
  be supplied at runtime with `Asset::provide`.
- `Asset::feature`, `Asset::crate_name` and `Asset::is_embedded`, and an
  `Error::NotLoaded` message that names the feature to enable.
