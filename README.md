# The SpongeBob SquarePants Movie

[![Build Status]][actions] [![US Progress]][treemap] [![EU Progress]][treemap] [![DE Progress]][treemap] <!--[![Code Progress]][progress] [![Data Progress]][progress]--> [![Discord Badge]][discord]

[Build Status]: https://github.com/seilc/tssm/actions/workflows/build.yml/badge.svg
[actions]: https://github.com/seilc/tssm/actions/workflows/build.yml
[US Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Ftssm%2FUS.json
[EU Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Ftssm%2FEU.json
[DE Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Ftssm%2FDE.json
[treemap]: https://seilc.github.io/tssm/treemap.png
<!--
decomp.dev progress badges (hidden until the project is registered on decomp.dev)
See https://decomp.dev/api for an API overview.
-->
[Code Progress]: https://decomp.dev/seilc/tssm.svg?mode=shield&measure=code&label=Code
[Data Progress]: https://decomp.dev/seilc/tssm.svg?mode=shield&measure=data&label=Data
[progress]: https://decomp.dev/seilc/tssm
[Discord Badge]: https://img.shields.io/discord/829152115322257436?color=%237289DA&logo=discord&logoColor=%23FFFFFF
[discord]: https://discord.gg/dVbGFdYU6A

A work-in-progress decompilation of *The SpongeBob SquarePants Movie* for the GameCube.

The game runs on [EvilEngine](https://heavyironmodding.org/wiki/EvilEngine), Heavy Iron Studios' (unofficially named)
game engine for the PlayStation 2, GameCube, and Xbox. Much of the engine code comes from the decompilations of the
[Ratatouille prototype](https://github.com/seilc/rat), [Rise of the Underminer](https://github.com/seilc/rotu), and
[The Incredibles](https://github.com/seilc/incredibles), since these games share the engine. EvilEngine itself is also
being decompiled, in [evilengine](https://github.com/seilc/evilengine).

This repository started from the community decompilation [bfbbdecomp/tssm](https://github.com/bfbbdecomp/tssm) at
commit [`50ea0176`](https://github.com/bfbbdecomp/tssm/commit/50ea0176), and it keeps that history. Later changes
there aren't merged here, apart from a build system update.

![Progress treemap][treemap]

This repository does **not** contain any game assets or assembly whatsoever. An existing copy of the game is required.

The code from bfbbdecomp/tssm was written by its contributors. Work here after `50ea0176` is done with the help of an
LLM, then reviewed and checked against the original binaries. Matching code is byte-for-byte identical to the
original. Names, types, and the layout of the source may still be guesses where the binaries don't show them.

## Versions

| Version | Disc ID | What it is |
| --- | --- | --- |
| `US` | `GGVE78`<br>`GGVP78` | USA, Rev 1<br>Europe (English) |
| `EU` | `GGVX78` | Europe (French/Dutch) |
| `DE` | `GGVD78` | Germany (*SpongeBob Schwammkopf: Der Film*) |

## Dependencies

### Windows

On Windows, it's **highly recommended** to use native tooling. WSL or msys2 are **not** required.  
When running under WSL, [objdiff](#diffing) is unable to get filesystem notifications for automatic rebuilds.

- Install [Python](https://www.python.org/downloads/) and add it to `%PATH%`.
  - Also available from the [Windows Store](https://apps.microsoft.com/store/detail/python-311/9NRWMJP3717K).
- Download [ninja](https://github.com/ninja-build/ninja/releases) and add it to `%PATH%`.
  - Quick install via pip: `pip install ninja`

### macOS

- Install [ninja](https://github.com/ninja-build/ninja/wiki/Pre-built-Ninja-packages):

  ```sh
  brew install ninja
  ```

- Install [wine-crossover](https://github.com/Gcenx/homebrew-wine):

  ```sh
  brew install --cask --no-quarantine gcenx/wine/wine-crossover
  ```

After OS upgrades, if macOS complains about `Wine Crossover.app` being unverified, you can unquarantine it using:

```sh
sudo xattr -rd com.apple.quarantine '/Applications/Wine Crossover.app'
```

### Linux

- Install [ninja](https://github.com/ninja-build/ninja/wiki/Pre-built-Ninja-packages).
- For non-x86(_64) platforms: Install wine from your package manager.
  - For x86(_64), [wibo](https://github.com/decompals/wibo), a minimal 32-bit Windows binary wrapper, will be automatically downloaded and used.

## Building

- Clone the repository:

  ```sh
  git clone https://github.com/seilc/tssm.git
  ```

- Using [Dolphin Emulator](https://dolphin-emu.org/), extract your game to `orig/<VERSION>`, such as `orig/US`.
  - To save space, the only necessary file is `sys/main.dol`. Any others can be deleted.
- Configure:

  ```sh
  python configure.py          # USA
  python configure.py -v EU    # Europe (French/Dutch)
  python configure.py -v DE    # Germany
  ```

- Build:

  ```sh
  ninja
  ```

  The game's executable is written to `build/<VERSION>/main.dol`.

## Running

To run a build, copy its executable over `sys/main.dol` in a full extracted copy of the disc, then open that file in
Dolphin.

## Diffing

Once the initial build succeeds, an `objdiff.json` should exist in the project root.

Download the latest release from [encounter/objdiff](https://github.com/encounter/objdiff). Under project settings, set `Project directory`. The configuration should be loaded automatically.

Select an object from the left sidebar to begin diffing. Changes to the project will rebuild automatically: changes to source files, headers, `configure.py`, `splits.txt` or `symbols.txt`.

![](assets/objdiff.png)

## Credits

**[bfbbdecomp/tssm](https://github.com/bfbbdecomp/tssm)** -
The community decompilation this repository started from (at `50ea0176`), and
[its contributors](https://github.com/bfbbdecomp/tssm/graphs/contributors).

**[aidp2/tssm-decomp-fork](https://github.com/aidp2/tssm-decomp-fork)** -
An LLM-assisted decompilation by [@aidp2](https://github.com/aidp2), released under CC0. It was the first draft of
`zUI.cpp`, `zUICustom.cpp`, `zUIMgr.cpp`, and `zUIText.cpp`. It was also a reference for other files converted on
November 15 and 16, 2026. It showed the order of the includes in the `xWad` and `zWad` files too.

**[@encounter](https://github.com/encounter)** -
Creating [decomp-toolkit](https://github.com/encounter/decomp-toolkit),
[dtk-template](https://github.com/encounter/dtk-template), and [objdiff](https://github.com/encounter/objdiff).

Code from the Ratatouille, Rise of the Underminer, and Incredibles decompilations is credited in those repositories.
