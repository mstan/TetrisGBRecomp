# Tetris

This title uses the pinned [gbcllr engine](https://github.com/mstan/gbcllr) for its launcher, native execution, input, audio, saves, mods and packaging. The title repository contains identity and presentation data only.

## Build

Clone with `git clone --recurse-submodules https://github.com/mstan/TetrisGBRecomp.git`. Install Python 3.11 or later, CMake, Ninja, GCC or Clang and SDL2. On Windows use MinGW. Supply the original cartridge matching `games.json`:

```sh
python gbcllr/tools/title.py --manifest games.json --rom tetris=/owned/tetris.gb --build-dir build --quality quick --jobs 8
```

Run `build/gbcllr-run` (`.exe` on Windows), choose the original cartridge in the launcher, then Play. No cartridge, firmware, generated game code or private runtime is committed. HLE is the default. A quick build is for development; optimized packages are produced by the engine packager from qualified source.

## Play

Arrow keys move, Z is A, X is B, Enter is Start, and Right Shift is Select. Esc opens the shared menu. Hold Tab for 2x turbo; controls can be rebound. Older launcher control preferences start fresh. Palette, screen effect, frame border and the optional FPS counter are under Mods.

The original game uses a fixed 160 by 144 playfield and has no battery-backed save. No widescreen control is offered. Current-build checkpoints and rewind are provided by the engine.

Older releases and their build instructions refer to the previous implementation. This source revision does not claim new Linux, Steam Deck or multiplayer qualification.

## License

For this project's code covered by the [PolyForm Noncommercial License](LICENSE),
[PERMISSIONS.md](PERMISSIONS.md) grants standing permission for voluntary
donations, sponsorships, and advertising revenue, including support for broader
development initiatives. Payment must not buy access to the software, games
built with it, or their updates, features, or game content, including early access.

Matthew Stanley has authority from the relevant copyright holders to grant
these permissions for the project's PolyForm-covered code. Third-party
components and code explicitly licensed under other terms retain those terms.
