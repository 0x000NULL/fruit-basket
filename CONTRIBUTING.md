# Contributing to fruit-basket

fruit-basket holds the frontend crates that the Fruit Basket emulators and the launcher share:

- `basket-ui`: the design language as a software renderer.
- `basket-app`: audio, pacing, saves, slots, settings, library, gamepads.
- `basket-build`: the Windows exe icon and version block.

Every emulator pins a tag of this repository. So a change here reaches players only through the
release order in [docs/RELEASING.md](docs/RELEASING.md).

## Rules

- Changes are additive by default. A new field on a public struct breaks the apps that build those
  literals. A new variant on a public enum breaks the apps that match exhaustively. So add trait
  methods with a default, new functions and new types instead. A breaking change waits for a minor
  release. It's listed in `CHANGELOG.md` with what each app has to fix.
- Shared dependencies move together. The API carries `minifb`, `tiny-skia`, `gilrs` and `toml`
  types, so their majors are pinned across every repository. Read [docs/DEPS.md](docs/DEPS.md)
  before you bump one.
- Design tokens stay in step. A test checks `basket-ui/tokens.json` and `tokens.rs` against each
  other.
- The disc-probe test files are synthetic. They are built by code and contain no data from a
  commercial disc ([testdata/disc-probe/README.md](testdata/disc-probe/README.md)).
- Commits and tags are signed. Tags are never moved or reused. A broken release gets a new patch
  version.

## Commands

```sh
cargo test --workspace
cargo clippy --workspace --all-targets
cargo +1.89 test --workspace --locked      # the workspace rust-version
```

Linux builds need the ALSA and udev headers (`libasound2-dev libudev-dev`).

## CI

`.github/workflows/ci.yml` runs the tests on stable and on the workspace `rust-version` (from the
committed lockfile). It runs on GitHub-hosted runners, for every push to `main`, every tag and every
pull request.
