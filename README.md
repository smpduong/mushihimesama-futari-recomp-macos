# Mushihimesama Futari recompilation sources

This repository contains the authored host/runtime integration, a pinned ReXGlue
SDK patch, and a source-only workflow for generating and compiling a supported
Mushihimesama Futari Ver. 1.5 build from game files supplied by the user. It
does not contain game files, DLC, generated guest code, shaders, compiled
outputs, caches, saves, or replays. It is not a decompilation release.

The build workflow accepts one exact nine-XEX Ver. 1.5 set; paths and SHA-256
values are recorded in [`config/futari15x360.json`](config/futari15x360.json).
It generates guest translations locally from those inputs. It does not use
private decompilation overrides or a prebuilt guest/runtime cache. The base
build does not require DLC. See [`docs/BUILDING.md`](docs/BUILDING.md) for
prerequisites, commands, and the current build-validation boundary.

## Build and play on Apple silicon

Start with the [supported Ver. 1.5 game files and build tools](docs/BUILDING.md).
From the source clone, point the build at your extracted Xbox 360 game:

```sh
python3 -B scripts/futari.py --game-dir "$HOME/Games/Futari-15" \
  --build-root "$HOME/futari-build" --stage build
```

No DLC is needed to compile the base game. For the local Finder app, see the
[profile staging and packaging commands](docs/BUILDING.md#optional-personal-app-packaging).
The repository distributes source only, not a prebuilt app.

A cold Apple-silicon build and signed local package were verified. Live testing
covered keyboard play and a saved replay through Game Over in Arrange Novice,
plus playback of an older cross-build replay in Black Label Xbox 360. Other
modes, longer runs, physical controllers and other Macs were not covered by
this test. See [keyboard and replay controls](docs/BUILDING.md#keyboard-and-experimental-replay-testing-on-macos).

The root [`LICENSE`](LICENSE) covers original project-authored material only.
Third-party notices and license scope are in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). No game or game-data license
is provided.

## Source-only checks

The CI workflow runs the exact-tree source hygiene guard and selected synthetic
tests. To run the same bounded checks locally:

```sh
python3 -B scripts/check_public_tree.py
python3 -B -m unittest \
  scripts.test_public_source_hygiene \
  scripts.test_build_from_game \
  scripts.test_public_output_guard \
  scripts.test_source_setup_archive.SourceSetupArchiveTests.test_archive_contains_exact_allowlist_and_no_unlisted_asset \
  scripts.test_source_setup_archive.SourceSetupArchiveTests.test_existing_archive_is_never_overwritten \
  scripts.test_source_setup_archive.SourceSetupArchiveTests.test_missing_allowlisted_file_fails_before_creation
```

These checks do not download the game or run a build, launch the game, or prove
gameplay compatibility. Optional upstream SDK test targets are disabled in the
documented build because they include PPC assembler and test configurations
not required by this project; this repository does not claim those tests pass.
