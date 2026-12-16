# fruit-basket

These are the shared frontend crates behind Fruit Basket: 15 console emulators and one launcher for Windows, macOS and Linux; no BIOS files needed.

<img src="docs/media/hero.png" alt="Crabapple's library screen, drawn with basket-ui" width="480">

[![Download the Fruit Basket launcher](https://img.shields.io/badge/download-Fruit%20Basket%20launcher-c0392b)](https://projects.ethanaldrich.net/fruit-basket/launcher/)

Or download one emulator alone: https://projects.ethanaldrich.net/fruit-basket/

Two Fruit Basket emulators use these crates: Strawberry, a Game Boy Advance emulator, and Crabapple, an NES
emulator. The Fruit Basket launcher uses them too. They have the design language, the software renderer and the
desktop plumbing every emulator needs. So that only gets written once.

| crate | what it is |
|---|---|
| `basket-ui` | The design language ("paper, ink, one red") as a window-resolution software renderer: `tokens` (with `tokens.json`, kept in step by a test), `canvas` (tiny-skia + direct pixel writes), `text` (embedded OFL faces rasterised by fontdue), `widgets`, `drawings` (an SVG-subset parser for line art), `mark` (16x16 pixel marks from SVG), `fmt` (copy rules), `input` (per-frame input snapshot, rebindable key and pad maps over a `ButtonSet`, menu navigation through `MenuRoles`). |
| `basket-app` | The emulator-independent half of a frontend: `audio` (SPSC ring, resampler, cpal stream), `pacing` (frame clock), `saves` (`.sav` files over a `SaveRam`), `slots` (eight save-state slots per game in an app-defined `SlotFormat` over a `Snapshot`, plus a `<stem>.s<N>.png` picture when `Snapshot::picture_rgb` gives one), `prefs` (settings-file mechanics: unknown keys kept, a bad value costs only its key), `library` (folder scan, display names, index cache, label art and `covers/<stem>.png` copies of title captures, optional per-ROM system tags for library tabs, with the console behind a `Platform`), `pads` (gilrs gamepads to per-port masks and analog stick axes, and rumble through force feedback, one strength or one per motor), `icon` (the window icon on Windows and X11). |
| `basket-build` | `build.rs` helper: the exe icon and version block on Windows. |

An app supplies its console through small types:

- the picture size (`basket_ui::Screen`)
- a colour table for `Canvas::blit_indexed` (texel bit 15 = transparent)
- a `ButtonSet`
- implementations of `SaveRam`, `Snapshot` and `Platform`

## Using it

```toml
[dependencies]
basket-ui = { git = "https://github.com/0x000NULL/fruit-basket", tag = "v0.6.0" }
basket-app = { git = "https://github.com/0x000NULL/fruit-basket", tag = "v0.6.0" }

[build-dependencies]
basket-build = { git = "https://github.com/0x000NULL/fruit-basket", tag = "v0.6.0" }
```

Apps that pin their renders can turn on `basket-ui`'s `testing` feature in their dev-dependencies. It exposes
`Canvas::data` and `fmt::test_clock`. That's a frozen UTC clock, so date text doesn't depend on the host.

The crates use edition 2024 and need Rust 1.89 or later. Their API exposes `minifb`, `tiny-skia`, `gilrs` and
`toml` types. So an app has to pin those crates at the majors in [docs/DEPS.md](docs/DEPS.md).
[CHANGELOG.md](CHANGELOG.md) lists what changed in each release.

Linux builds need ALSA and udev headers (`libasound2-dev libudev-dev`).

## Docs

- [CHANGELOG.md](CHANGELOG.md): every release, and what an app fixes when it re-pins.
- [docs/ECOSYSTEM.md](docs/ECOSYSTEM.md): every fruit, the launcher, this repo and the site, and
  who depends on what.
- [docs/LAUNCHER-CONTRACT.md](docs/LAUNCHER-CONTRACT.md): the `LAUNCHER` file keys, the feed's
  fields, and the flags and files a fruit must support.
- [docs/RELEASING.md](docs/RELEASING.md): the release order from a fruit-basket tag to the signed
  feed.
- [docs/DEPS.md](docs/DEPS.md): the shared dependency versions and how to bump them together.

## How it's built

Most of this code is written by an AI coding agent. I set the rules it works under and the
documents it can use. I write some of the code myself and review the rest. I test the builds by
hand and decide what ships.

## License

MIT (see `LICENSE`). The bundled fonts (Archivo, Source Serif 4, IBM Plex Mono) are under the
SIL Open Font License 1.1. Their licence texts are in `basket-ui/assets/fonts/`. The MIT License
doesn't cover the Fruit Basket names, marks and icons. See `NOTICE`.

Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: see
[SECURITY.md](SECURITY.md).
