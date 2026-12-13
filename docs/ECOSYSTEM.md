# The Fruit Basket ecosystem

Fruit Basket is a set of emulators and a recompiler by Ethan Aldrich, one fruit for each console,
plus a launcher that installs, updates and starts them from one window. The fruit is the name of
the program. Consoles whose pixels you can see get a pixel-art fruit; the rest are drawn sharp.

Public site: https://projects.ethanaldrich.net/fruit-basket/

## The fruits

Status is the fruit's `status` in the launcher feed (`released` or `growing`); Grenadine has no
feed entry. Every repo below is public on GitHub under `0x000NULL`; builds are published on the site.
Latest is the newest release on the site as of 2026-12-12. Peach (No. 13) went live in the feed at
v0.1.0, an early preview, on 2026-12-11 (site `54ceaa8`). Starfruit (No. 5) went live in the
feed at v1.0.0 on 2026-10-15 (site `049ea9b`). Kumquat (No. 14) went live at v1.0.0 the same day, alongside Fig
v1.0.1 (site `0efa154`). The five classic fruits (Nos. 11, 17, 18,
21 and 22) went live at v1.0.0 on 2026-10-13 (site `a929266`).

| No. | Fruit | System | Repo | Binary | Status | Latest |
|---:|---|---|---|---|---|---|
| 1 | Pomegranate | PlayStation 2 | `pomegranate` | `ps2emu` | released | v0.6.1 |
| 2 | Strawberry | Game Boy Advance | `strawberry` | `strawberry` | released | v1.7.1 |
| 3 | Grenadine | PlayStation 2 static recompiler | `grenadine` | `recomp` (a tool, not an emulator) | paused, no build, not in the feed | none |
| 4 | Fig | PlayStation | `fig` | `fig` | released | v1.0.1 |
| 5 | Starfruit | Nintendo 64 | `starfruit` | `starfruit` | released | v1.0.0 |
| 6 | Mangosteen | GameCube | `mango` | none yet | growing, in development, no build | none |
| 7 | Crabapple | NES / Famicom | `crabapple` | `crabapple` | released | v1.0.0 |
| 8 | Mulberry | SNES | `mulberry` | `mulberry` | released | v0.3.1 |
| 9 | Olive | Game Boy and Game Boy Color | `olive` | `olive` | released | v0.3.0 |
| 10 | Pear | DS | `pear` | `pear` | released | v1.0.0 |
| 11 | Plum | Genesis / Mega Drive | `plum` | `plum` | released | v1.0.0 |
| 13 | Peach | Sega Saturn | `peach` | `peach` | released, early preview | v0.1.0 |
| 14 | Kumquat | PSP | `kumquat` | `kumquat` | released | v1.0.0 |
| 17 | Cherry | Master System and Game Gear | `cherry` | `cherry` | released | v1.0.0 |
| 18 | Kiwi | PC Engine / TurboGrafx-16 | `kiwi` | `kiwi` | released | v1.0.0 |
| 21 | Durian | Neo Geo (MVS and AES) | `durian` | `durian` | released | v1.0.0 |
| 22 | Coconut | Atari 2600 | `coconut` | `coconut` | released | v1.0.0 |

- **Pomegranate** (No. 1) is a PS2 emulator in C++20 for Windows and Linux. It needs no BIOS
  dump. It does not use the fruit-basket crates. It keeps its saves and settings in a data folder
  (`{data}` in its launch templates).
- **Strawberry** (No. 2) is a GBA emulator in Rust for Windows, macOS and Linux. Its frontend is
  built on `basket-ui`, `basket-app` and `basket-build`.
- **Grenadine** (No. 3) turns a PS2 game's ELF or disc image into a native binary: Pomegranate,
  pressed. The tool is called `recomp`; its repo is `grenadine`. It is paused after milestone M3.4,
  with no build, so it has no `LAUNCHER` file and no feed entry.
- **Starfruit** (No. 5) is a Nintendo 64 emulator in Rust for Windows, macOS and Linux (`.z64`,
  `.n64`, `.v64`, also inside a `.zip`), on the fruit-basket crates (v0.6.0). It needs no PIF ROM:
  it boots cartridges with its own CIC/IPL3 HLE. The RDP is a clean-room software rasteriser with no
  microcode HLE. Desktop builds are PGO-built and keep their threads on one L3 cache group
  (`STARFRUIT_PIN=0` turns that off). GoldenEye passes the speed gate on a quiet machine and can drop
  frames in heavy scenes on a loaded one or on phones (2026-10-15). It is on CORE-ABI v1.5.
  Released v1.0.0 on 2026-10-15 (tag on `8ab3a1b`).
- **Crabapple** (No. 7) is an NES and Famicom emulator in Rust for Windows, macOS and Linux,
  built on the fruit-basket crates like Strawberry.
- **Mulberry** (No. 8) is an SNES emulator in Rust for Windows, macOS and Linux (`.sfc`,
  `.smc`), on the fruit-basket crates.
- **Olive** (No. 9) is a Game Boy and Game Boy Color emulator in Rust for Windows, macOS and
  Linux (`.gb`, `.gbc`), on the fruit-basket crates. It is the first user of v0.5.0's rumble
  (MBC5 rumble carts) and library system tags (its All / Game Boy / Color tabs).
- **Fig** (No. 4) is a PlayStation emulator in Rust for Windows, macOS and Linux (`.cue`,
  `.chd`, `.iso`, `.m3u`), on the fruit-basket crates (v0.6.0, the first user of its stick axes
  and two-motor rumble). Like Pomegranate it needs no BIOS dump: it boots discs directly on its
  own HLE kernel. Released v0.1.0 and v0.1.1 on 2026-10-08, v0.2.0 (timing accuracy) and v1.0.0
  (CHD, `.m3u` playlists, the desktop DualShock) the same day; its feed `oldest` is v1.0.0.
  v1.0.1 (2026-10-15, tag on `cef65e1`) fixes torn movies: the MDEC now takes time to decode, as
  the hardware does. Its save-state format changed, so v1.0.0 states don't load.
- **Pear** (No. 10) is a DS emulator in Rust for Windows, macOS and Linux (`.nds`), on the
  fruit-basket crates (v0.5.0). It needs no BIOS or firmware dumps (direct boot, HLE BIOS,
  synthesized firmware). It composes both screens into one `Screen` and maps the mouse to the touch
  screen. Released v0.1.0 and v0.1.1 on 2026-10-07, v0.2.0 (3D accuracy) and v1.0.0 (speed,
  firmware settings kept) on 2026-10-08; no DSi mode.
- **Plum** (No. 11) is a Genesis / Mega Drive emulator in Rust for Windows, macOS and Linux
  (`.md`, `.gen`, `.smd`, also inside a `.zip`), on the fruit-basket crates (v0.6.0). Cartridges
  only, with no BIOS. Released v1.0.0 on 2026-10-13 (tag on `c3cdba1`).
- **Kumquat** (No. 14) is a PSP emulator in Rust for Windows, macOS and Linux (`.iso`, `.cso`,
  `.chd` and DRM-free `EBOOT.PBP`), on the fruit-basket crates (v0.6.0). Like Fig it needs no
  firmware: it runs games on its own clean-room HLE kernel, with its own ATRAC3/ATRAC3plus decoder
  and the `rusty_h264` crate for movies. The memory stick is a folder in its data directory. It is
  the first core on CORE-ABI v1.6. Released v1.0.0 on 2026-10-15 (tag on `37d56d2`).
- **Cherry** (No. 17) is a Master System, Mark III and Game Gear emulator in Rust for Windows,
  macOS and Linux (`.sms`, `.gg`, also inside a `.zip`), on the fruit-basket crates (v0.6.0). It
  needs no BIOS: it boots straight into the cartridge. Released v1.0.0 on 2026-10-13 (`41aa1d1`).
- **Kiwi** (No. 18) is a PC Engine / TurboGrafx-16 emulator in Rust for Windows, macOS and Linux
  (`.pce`, HuCards only), on the fruit-basket crates (v0.6.0). HuCards need no BIOS. Released
  v1.0.0 on 2026-10-13 (`120ded9`).
- **Durian** (No. 21) is a Neo Geo (MVS and AES cartridge) emulator in Rust for Windows, macOS and
  Linux, on the fruit-basket crates (v0.6.0). It plays MAME-style `.zip` sets (`mslug.zip`) and
  `.neo` files. It has its own clean-room HLE BIOS, so it needs no BIOS file. A set's chips share
  no one game extension, so the launcher finds sets through the feed's `members` key (launcher
  v1.4.0, see [LAUNCHER-CONTRACT.md](LAUNCHER-CONTRACT.md#members)). It is the first core on
  CORE-ABI v1.4. Released v1.0.0 on 2026-10-13 (`3f748f2`).
- **Coconut** (No. 22) is an Atari 2600 emulator in Rust for Windows, macOS and Linux (`.a26`,
  also inside a `.zip`), on the fruit-basket crates (v0.6.0). The 2600 has no BIOS. Released
  v1.0.0 on 2026-10-13 (`d6f8820`).
- **Growing** fruits are planned. They are listed in the feed with no builds, so the launcher can
  show them and alert when one ripens (is released).

The launcher reads every fruit's details (extensions, launch arguments, cover paths) from the
feed. [LAUNCHER-CONTRACT.md](LAUNCHER-CONTRACT.md) describes them.

## The other pieces

- **The launcher**: repo [`fruit-basket-launcher`](https://github.com/0x000NULL/fruit-basket-launcher)
  (public), binary `fruitbasket`. A Rust app on the fruit-basket crates. It shows the game
  library, installs, updates and rolls back fruits, starts games (with couch mode for a
  controller and a TV), and updates itself from v1.0.0 on. v1.4.0 (`292134d`, 2026-10-13) added
  icons for the five classic fruits and the feed's `members` key, for Durian's Neo Geo sets.
  v1.5.0 (`976a662`, mirrored to the site at `a7a5a21` on 2026-10-15, so it is the feed's
  `launcher` entry) adds Kumquat's icon.
- **fruit-basket** (this repo, public): `basket-ui`, `basket-app` and `basket-build`, the frontend
  crates the Rust fruits and the launcher share: the design language and software renderer,
  audio, pacing, saves, save-state slots, settings, the library, gamepads, the window icon and
  the Windows exe resources. Apps pin it by git tag.
- **The site and its feed**: https://projects.ethanaldrich.net/fruit-basket/ (its source repo is
  private). Every fruit has a directory with its `README`, `CHANGELOG.txt`, mirrored GitHub
  releases, any nightly build, and a hand-written `LAUNCHER` file. A generator turns those into
  `feed.json`: every fruit, every build with its SHA-256 and size, and the launcher's own newest
  release. The feed is signed with minisign (`feed.json.minisig`, key ID `9A7C56F99E6460E9`).
  The launcher trusts a build only when its hash is in a feed whose signature checks out.
- **Fruit Basket for iOS**: repo `fruit-basket-ios`, App Store name "Fruit Basket Emu",
  on TestFlight since 2026-10-04 (0.10.0, build `20261016.1508`, since 2026-10-16). One SwiftUI app
  with thirteen cores built in: Strawberry, Fig, Crabapple, Mulberry, Olive, Pear, Plum, Cherry,
  Kiwi, Durian, Coconut, Kumquat (0.9.0) and Starfruit (0.10.0). Kumquat and Starfruit run on a
  frame queue, two frames ahead of the screen. The App Store forbids downloading code, so it does not use the feed,
  the `LAUNCHER` files or the launcher's install flow, and its Basket tab lists the built-in and
  growing fruits. It links each core in-process through a C ABI (each fruit's `*-ffi` crate, such
  as `gba-ffi` in strawberry or `durian-ffi` in durian, pinned by git rev; the contract is the
  iOS repo's `docs/CORE-ABI.md`). That contract is at v1.6: v1.4 added games made of several files
  (zip sets) for Durian, v1.5 is Starfruit's (Nintendo 64), and v1.6 Kumquat's (UMD images and
  the memory stick). It uses none of the fruit-basket crates. Its design comes from the mobile mockups and their token file, a sibling of
  `basket-ui/tokens.json`. No PS2 for now.
- **Fruit Basket for Android**: repo `fruit-basket-android`. One Kotlin/Compose app
  with the same thirteen cores as iOS built in through a single cdylib, `rust/fbandroid`, over the
  same `*-ffi` crates (CORE-ABI up to v1.6). It does not use the feed, the `LAUNCHER` files or the
  fruit-basket crates. It ships as a signed APK on the site under `site/fruit-basket/android/`;
  that directory has no `LAUNCHER` file, so the APK never enters the feed. v0.7.0 (versionCode 8)
  added Kumquat and Fig v1.0.1 on 2026-10-15, v0.8.0 (versionCode 9) Starfruit on 2026-10-16, and
  v0.8.1 (versionCode 10, polish) is live on the site since 2026-10-16 (`977013d`). From v0.2.0 it updates itself in-app from the site's own
  `fruit-basket/android/update.json`, signed with the feed's key (ID `9A7C56F99E6460E9`) and
  verified by `fbandroid` with `minisign-verify`. It checks the APK's size, SHA-256, versionCode
  and signing certificate, then hands it to Android's installer. The launcher's feed is not
  involved.

## Who depends on what

```
                         fruit-basket (this repo, git tags)
                     basket-ui  ·  basket-app  ·  basket-build
                       │               │                 │
              ┌────────┘               │                 └────────┐
              ▼                        ▼                          ▼
     Strawberry, Crabapple,    (every Rust fruit            the launcher
     Mulberry, Olive, Fig,      uses all three)       (fruit-basket-launcher)
      Pear, Plum, Cherry,
     Kiwi, Durian, Coconut,
       Kumquat, Starfruit
              │                        │                          ▲
              │  GitHub releases       │                          │ reads and verifies
              ▼                        ▼                          │ feed.json + .minisig,
   ┌──────────────────────────────────────────────────┐           │ downloads builds
   │ the site: mirrors releases, LAUNCHER files       │───────────┘
   │ → feed.json, signed                              │
   └──────────────────────────────────────────────────┘
              ▲                        ▲
              │ GitHub releases        │ its own GitHub releases
         Pomegranate              the launcher
     (pomegranate,          (the feed's "launcher" entry is
     no fruit-basket crates)   its self-update)
```

- Strawberry, Crabapple, Mulberry, Olive, Pear, Fig, Plum, Cherry, Kiwi, Durian, Coconut, Kumquat,
  Starfruit and the launcher depend on all three fruit-basket crates, each pinning a tag. After a dependency refresh
  ([DEPS.md](DEPS.md)) all of them pin the same one. A feature release need only be adopted by the apps that use it. As of 2026-10-07 the
  six fruits and the launcher (v1.3.0) all pin v0.5.0. The launcher uses neither rumble nor
  system tags: its GB/GBC label reads the cartridge header itself. Plum, Cherry, Kiwi, Durian and
  Coconut pin v0.6.0 at their v1.0.0, and so do Kumquat and Starfruit.
- Pomegranate and Grenadine are C++ and use none of them.
- The launcher depends on every fruit only through the feed: the `LAUNCHER` contract and each
  fruit's command-line flags and file names. It never links against a fruit.
- The site depends on GitHub releases from every fruit and from the launcher.
- The iOS app depends on its thirteen Rust cores through their `*-ffi` crates, not on this repo. A
  change to a core's save-state format breaks iOS players' states (the app falls back to the
  battery save); a change to an `fb_*` signature needs a CORE-ABI version bump.
- The Android app depends on the same `*-ffi` crates, through `fbandroid`. A core's save-state
  format change breaks Android players' states too, the same as on iOS.
- The Android app's in-app updates depend on the site's `update.json` and on the feed's signing
  key. Rotating that key breaks updates for every Android install already out there.

[RELEASING.md](RELEASING.md) gives the order a coordinated release goes in, and
[DEPS.md](DEPS.md) the dependency versions the Rust repos share.
