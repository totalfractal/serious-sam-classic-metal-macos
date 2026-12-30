# Serious Sam Classic — native Metal for Apple Silicon

**The First Encounter** and **The Second Encounter** running through a **native Metal**
renderer on Apple Silicon. This is an experimental prototype built from
[tx00100xt/SeriousSamClassic-VK](https://github.com/tx00100xt/SeriousSamClassic-VK) 1.10.7
(commit [`510d36f`](https://github.com/tx00100xt/SeriousSamClassic-VK/commit/510d36f901cbe883c56b155b53717e4efdeb6522)).

A Metal-only build uses `-DUSE_SYSTEM_VULKAN=OFF -DSS_METAL_PROTOTYPE=ON`, does not compile
the Vulkan backend, and has no Vulkan loader or MoltenVK dependency. The render path is
**Serious Engine → Metal → GPU**.

> The Vulkan → MoltenVK port is a separate project:
> [`totalfractal/serious-sam-classic-vulkan-macos`](https://github.com/totalfractal/serious-sam-classic-vulkan-macos).
> This repository is the native Metal prototype.

The patched engine source is the
[`serious-sam-classic-metal-engine`](https://github.com/totalfractal/serious-sam-classic-metal-engine)
fork: default branch `metal-prototype` (tag `metal-preview-4`, commit
`84404867537f891ea392d76e65c1c88cfa500ab6`) on top of upstream. This repository is the
distribution — installer, combined patch, documentation and screenshots. It contains
**no game data and no prebuilt binaries**. You need your own copy of the game(s).

| TFE — Oasis flyover (Metal) | TFE — Oasis gameplay HUD (Metal) | TSE — TechTest (Metal) |
|---|---|---|
| ![TFE Metal Oasis flyover](screenshots/tfe-oasis-flyover-1.png) | ![TFE Metal Oasis HUD](screenshots/tfe-oasis-hud.png) | ![TSE Metal TechTest](screenshots/tse-techtest-1.png) |

*Native Metal prototype on an Apple M1 Pro, macOS 26.5.2, 1280×720 windowed. More captures in
[`screenshots/`](screenshots/) — flyover, water, fullscreen and TSE frames.*

## Status

**Experimental prototype.** What was verified on an Apple M1 Pro / macOS 26.5.2, arm64:

- **TFE** — recorded demo `auto-demo0001` reaches the **Oasis** flyover: scene geometry,
  textures, water, sky, transparency. A direct `+level Levels/06_Oasis.wld` run reaches
  first-person Oasis gameplay with the HUD, weapon, crosshair and health/ammo panels.
- **TSE** — recorded demo `auto-demo0001` reaches the **TechTest** area (jungle, temple,
  stone geometry, sky).
- **Lens flares** — depth-check visibility now reads the previous frame's depth. TFE
  Hatshepsut showed the sun flare while the depth point was visible and hid it when the
  point was behind geometry; the TSE demo showed the same sun flare in TechTest. The
  engine's existing visibility cache delays the result by one frame.
- **Fullscreen smoke** — TFE Oasis at 2560×1440 worked.
- **Installer** — a clean end-to-end run from a fresh copy of this repository cloned the
  fork at the pinned commit, built and installed both games, created both app bundles and
  shortcuts, and wrote `sam_iGfxAPI=2` settings. The installed TFE bundle rendered Oasis
  with the HUD and the installed TSE bundle played the demo. Re-running the installer
  reused the existing source checkout.
- `otool -L` on the Metal-only Engine dylib lists `Metal.framework`,
  `QuartzCore.framework`, `Foundation.framework` and **no** `libvulkan` / MoltenVK.
- Metal API Validation reported no errors in the final runs; the instrumented run was
  rendering about 60 frames per second at 1280×720 (an observation, not a benchmark).
- Not verified: a full playthrough, long sessions, other Macs or older macOS versions.

See [`docs/METAL-PROTOTYPE.md`](docs/METAL-PROTOTYPE.md) for the design, the complete
verified list and the prototype's limitations.

## Requirements

- Apple Silicon Mac (arm64), macOS 11 or newer. **Tested on M1 Pro / macOS 26.5.2 only.**
- Xcode Command Line Tools (`xcode-select --install`) — the macOS SDK provides Metal.
- [Homebrew](https://brew.sh): `cmake ninja sdl2 bison flex libogg libvorbis zlib-ng`.
  **No `vulkan-loader`, `vulkan-headers` or `molten-vk` are needed for the Metal build.**
- Your own purchased game data (Steam 41050 for TFE, 41060 for TSE) containing the game's
  `*.gro` archives, `Levels/`, `Scripts/` and the rest of the content.
- About 2 GB of free disk space.

## Installation

One line in Terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/totalfractal/serious-sam-classic-metal-macos/main/quick-install.sh | bash
```

The script looks for game data in the usual locations (Steam, `~/Downloads`, `~/Desktop`,
`~/Documents`, `~/Games`) and in an already-installed source tree. If the folders are
somewhere else, pass them explicitly — a folder with `1_00c.gro` / `SE1_00.gro`, or a
parent folder that contains both:

```sh
curl -fsSL https://raw.githubusercontent.com/totalfractal/serious-sam-classic-metal-macos/main/quick-install.sh \
  | bash -s -- "/path/to/Serious Sam Classic TFE" "/path/to/Serious Sam Classic TSE"
```

Only one game:

```sh
curl -fsSL https://raw.githubusercontent.com/totalfractal/serious-sam-classic-metal-macos/main/quick-install.sh \
  | bash -s -- --only tfe -- "/path/to/Serious Sam Classic TFE"
```

Or clone this repository and run the local installer:

```sh
git clone https://github.com/totalfractal/serious-sam-classic-metal-macos.git
cd serious-sam-classic-metal-macos
bash quick-install.sh
```

Options:

```
--res 2560x1440   set the initial video mode (WxH)
--only tfe|tse    build only one part
--root DIR        install/build directory
--no-links        do not create shortcuts in ~/Applications
--skip-deps       do not run brew install for missing dependencies
--clean           remove build/ and stage/ and rebuild from scratch
--help
```

### What the installer does

1. Checks Apple Silicon, the Command Line Tools and the Homebrew dependencies
   (`cmake ninja sdl2 bison flex libogg libvorbis zlib-ng` and `git`). Missing formulae are
   installed with `brew install` unless `--skip-deps` is given. **No Vulkan loader,
   Vulkan headers or MoltenVK are needed.**
2. Clones `totalfractal/serious-sam-classic-metal-engine` at the pinned commit
   `84404867537f891ea392d76e65c1c88cfa500ab6` into
   `~/Library/Application Support/SeriousSamClassic-Metal-macOS/source/SeriousSamClassic`.
   No patch is applied by the installer: the fork branch already contains the Metal backend.
3. Copies your game data into `SamTFE/` and/or `SamTSE/` (without your Windows `Bin/`),
   configures with CMake **Ninja**, Release, `arm64`, `USE_SYSTEM_VULKAN=OFF`,
   `SS_METAL_PROTOTYPE=ON`, builds and installs the binaries into `Bin/`, then links the
   data files from `Bin/`.
4. Creates `apps/SeriousSamTFE-Metal.app` and/or `apps/SeriousSamTSE-Metal.app` with icons,
   start scripts, `Info.plist`, an ad-hoc signature and the usual `~/Applications` shortcuts.
5. Generates `Scripts/MacSettings.ini` with `sam_iGfxAPI=2;` (**native Metal**) and a video
   mode based on the main display.

Resulting layout with both games installed (default root):

```
~/Library/Application Support/SeriousSamClassic-Metal-macOS/
  source/SeriousSamClassic/       # fork source + your game data
    SamTFE/ ...
    SamTSE/ ...
  build/                          # Ninja build trees
  apps/SeriousSamTFE-Metal.app
  apps/SeriousSamTSE-Metal.app
  logs/tfe-metal-last.log
  logs/tse-metal-last.log
  logs/build-tfe.log
  logs/build-tse.log
  VERSION.txt
~/Applications/Serious Sam Classic Metal - The First Encounter.app  → symlink
~/Applications/Serious Sam Classic Metal - The Second Encounter.app → symlink
```

The `Metal` suffix is deliberate: these app bundles, bundle IDs, shortcuts and installation
directory are separate from the Vulkan and native OpenGL builds. The engine's own saves and
profiles in its standard directories are common to all builds.

### Video mode

The launcher starts the engine from `Bin/` and passes the generated settings with `+script` on
**every** launch:

```
~/Library/Application Support/SeriousSamClassic-Metal-macOS/source/SeriousSamClassic/SamTFE/Scripts/MacSettings.ini
~/Library/Application Support/SeriousSamClassic-Metal-macOS/source/SeriousSamClassic/SamTSE/Scripts/MacSettings.ini
```

They therefore override choices made in the in-game menu on the next start. Change the values
in that file, or re-run the installer with `--res WxH`, for example:

```sh
bash quick-install.sh --res 3456x2160
```

The generated file contains:

```
sam_iGfxAPI=2;                 // 2 = native Metal prototype; 0 would be OpenGL
sam_iScreenSizeI=...;
sam_iScreenSizeJ=...;
sam_iAspectSizeI=...;
sam_iAspectSizeJ=...;
sam_bFullScreen=1;
sam_bBorderLess=0;
sam_bWideScreen=0;
```

`sam_iGfxAPI=2` is what selects the Metal renderer; Vulkan is not compiled into this build.
`sam_bWideScreen` is intentionally `0`: it is the old 4:3 letterbox switch, not a 16:9 option;
the engine detects the display aspect itself. The installer uses the main display's
resolution and snaps 16:9 / 16:10 sizes (for example 3456×2234 → 3456×2160). For the best
chance of a usable first launch, the installer starts in fullscreen with the native resolution;
edit the generated file to choose a window manually. The launcher adds Homebrew's SDL/Sound
libraries to `DYLD_LIBRARY_PATH`, as required by the upstream build.

## Build from source

The source of truth is the fork's `metal-prototype` branch. Build it directly:

```sh
git clone --branch metal-prototype \
  https://github.com/totalfractal/serious-sam-classic-metal-engine.git
cd serious-sam-classic-metal-engine

# The First Encounter
cmake -S SamTFE/Sources -B build/tfe-metal-arm64 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DUSE_SYSTEM_VULKAN=OFF \
  -DSS_METAL_PROTOTYPE=ON \
  -DCMAKE_INSTALL_RPATH='@loader_path'
cmake --build build/tfe-metal-arm64 -j

# The Second Encounter
cmake -S SamTSE/Sources -B build/tse-metal-arm64 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DUSE_SYSTEM_VULKAN=OFF \
  -DSS_METAL_PROTOTYPE=ON \
  -DCMAKE_INSTALL_RPATH='@loader_path'
cmake --build build/tse-metal-arm64 -j
```

The single patch
[`patches/serioussamclassic-metal-macos.patch`](patches/serioussamclassic-metal-macos.patch)
applies to `tx00100xt/SeriousSamClassic-VK` @ `510d36f` and reproduces the same tree. It is
exactly `git diff 510d36f..metal-prototype` (57 engine files plus a README banner) and
contains both the shared macOS engine fixes and the native Metal backend:

```sh
git clone https://github.com/tx00100xt/SeriousSamClassic-VK.git
cd SeriousSamClassic-VK
git checkout 510d36f901cbe883c56b155b53717e4efdeb6522
git apply /path/to/repo/patches/serioussamclassic-metal-macos.patch
```

`SS_METAL_PROTOTYPE` defaults to `OFF` and is accepted only on Apple platforms. Enabling it
turns on the Objective-C++ compiler and links `Metal`, `QuartzCore` and `Foundation`.

## Run

The engine expects the executable in a `Bin/` subdirectory and the game data one level up
(or reachable through that directory). Put the built `SeriousSam` and its `*.dylib` files
(`libEngine.dylib` plus the game dylibs) in `.../TFE/Bin` or `.../TSE/Bin`, then start from
there with a script that selects Metal (`sam_iGfxAPI=2`):

```ini
# MetalDemo.ini — 1280x720 windowed, TFE example
sam_iScreenSizeI=1280;
sam_iScreenSizeJ=720;
sam_iAspectSizeI=16;
sam_iAspectSizeJ=9;
sam_bFullScreen=0;
sam_bBorderLess=0;
sam_bWideScreen=0;
sam_iGfxAPI=2;                 /* 2 = GAT_MTL (native Metal prototype) */
PlayDemo("auto-demo0001");
```

```sh
cd .../TFE/Bin
./SeriousSam +script /absolute/path/to/MetalDemo.ini
# or start a level directly:
./SeriousSam +script /absolute/path/to/MetalTest.ini +level Levels/06_Oasis.wld
```

`sam_iGfxAPI` values: `0` = OpenGL, `1` = Vulkan (only when compiled in), `2` = Metal
prototype. The Video Options → Graphics API list is built from the APIs actually compiled
in, with a proper index mapping; a Metal-enabled build gets a **Metal (prototype)** entry.

## What is changed

New backend files, once per game (`SamTFE/Sources`, `SamTSE/Sources`):

| File | Purpose |
|---|---|
| `Engine/Graphics/Metal/MtlMain.h` | `MtlMain` C++ interface, vertex and state structs (no Metal types in headers included by `.cpp` files) |
| `Engine/Graphics/Metal/MtlMain.mm` | Metal device, command queue, `CAMetalLayer`, runtime-compiled MSL shaders, pipeline/depth/sampler caches, texture registry, frame recording, clear emulation |
| `Engine/Graphics/Gfx_Metal.mm` | `CGfxLibrary::*_Metal`, matrix helpers, texture parameter decoding and upload |
| `Engine/Graphics/Gfx_wrapper_Metal.cpp` | `gfx*` callbacks backed by `MtlMain` |

Engine integration: `GAT_MTL = 2`, `gl_MtlMain`, `GfxValidApi`/`HasAPI`, the viewport,
raster lock, swap-buffer and window/canvas paths (`ViewPort.cpp`, `MainWindow.cpp`),
texture branches and function pointers (`Gfx_wrapper.cpp`), 2D fill/line/clear paths
(`DrawPort.cpp`, `DrawPort_RenderScene.cpp`), texture formats (`Texture.cpp`), Metal
adapters and the graphics-API menu (`Adapter.cpp`, `Menu.cpp`, `SeriousSam.cpp`), depth
check and benchmark strings, CMake options and sources. For lens flares,
`DepthCheck.cpp` reads one depth pixel per active flare point from the previous completed
Metal frame and compares it using the engine's existing one-frame-delayed visibility check.

Rendering details, coordinate/matrix conventions and the language workarounds needed to
mix engine headers with Objective-C++ are described in
[`docs/METAL-PROTOTYPE.md`](docs/METAL-PROTOTYPE.md).

## Limitations of the prototype

- No clip planes (mirrors/custom clips, same as the Vulkan port), no truform, no texture
  LOD bias, no gamma adjustment. Lens-flare visibility is a CPU readback of the previous
  frame's shared depth texture (one frame delay), not a GPU occlusion-query pool.
- No MSAA, no render-to-texture / shadow-map render passes.
- One frame in flight, `waitUntilCompleted` each frame — correctness first, not tuned for
  performance. No benchmark has been made.
- 2D points, 3D lines without index lists and `GrabScreen` are no-ops (same as the Vulkan
  port); only axis-aligned 2D lines are drawn.
- Windowed 1280×720 was tested, plus one 2560×1440 fullscreen smoke. A full playthrough,
  long sessions, other Macs and other macOS versions were not verified.
- The installed app bundles are ad-hoc signed, not notarized.

## License and credits

This patch and the Metal backend are licensed under the **GNU General Public License v2**
(see [`LICENSE`](LICENSE)). Serious Engine and Serious Sam are © Croteam; the upstream
SeriousSamClassic-VK fork is by tx00100xt and is based on sultim-t's Serious-Engine-Vk.
Screenshots show the game and its macOS window frame; game artwork is © Croteam and is
shown only as identification of what the build runs.
