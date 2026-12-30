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

This repository contains only the macOS/Metal patch, documentation and screenshots — **no
game data and no prebuilt binaries**. You need your own copy of the game(s).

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
- **Fullscreen smoke** — TFE Oasis at 2560×1440 worked.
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

## Build

The single patch
[`patches/serioussamclassic-metal-macos.patch`](patches/serioussamclassic-metal-macos.patch)
applies to `tx00100xt/SeriousSamClassic-VK` @ `510d36f` and contains both the shared macOS
engine fixes and the native Metal backend.

```sh
git clone https://github.com/tx00100xt/SeriousSamClassic-VK.git
cd SeriousSamClassic-VK
git checkout 510d36f901cbe883c56b155b53717e4efdeb6522
git apply /path/to/repo/patches/serioussamclassic-metal-macos.patch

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
check and benchmark strings, CMake options and sources.

Rendering details, coordinate/matrix conventions and the language workarounds needed to
mix engine headers with Objective-C++ are described in
[`docs/METAL-PROTOTYPE.md`](docs/METAL-PROTOTYPE.md).

## Limitations of the prototype

- No occlusion queries (lens-flare visibility returns not-visible, as in the Vulkan port on
  Apple Silicon), no clip planes, no truform, no texture LOD bias, no gamma adjustment.
- No MSAA, no render-to-texture / shadow-map render passes.
- One frame in flight, `waitUntilCompleted` each frame — correctness first, not tuned for
  performance. No benchmark has been made.
- 2D points, 3D lines without index lists and `GrabScreen` are no-ops (same as the Vulkan
  port); only axis-aligned 2D lines are drawn.
- Windowed 1280×720 was tested, plus one 2560×1440 fullscreen smoke. A full playthrough,
  long sessions, other Macs and other macOS versions were not verified.
- There is no installer or app bundle in this repository yet. The Vulkan repository's
  installer and `main` branch stay Vulkan-only.

## License and credits

This patch and the Metal backend are licensed under the **GNU General Public License v2**
(see [`LICENSE`](LICENSE)). Serious Engine and Serious Sam are © Croteam; the upstream
SeriousSamClassic-VK fork is by tx00100xt and is based on sultim-t's Serious-Engine-Vk.
Screenshots show the game and its macOS window frame; game artwork is © Croteam and is
shown only as identification of what the build runs.
