# AGENTS.md — TetherHMI

Native HMI client for the TetherWebUI HMI scene IR (Vulkan backend +
glyb glyph engine). Extracted from `Tether/examples/` — the C++ side
of the web⇄native parity contract whose source of truth lives in
`TetherWebUI/src/hmi/`.

## Layout

- `src/` — shared library code (`tether_hmi` static lib +
  `tether_hmi_glyb` text stack):
  - `HmiScene.hpp` — C++ model/parser of the scene IR (mirror of
    `TetherWebUI/src/hmi/scene.ts`)
  - `HmiVulkan.hpp/.cpp` — Vulkan renderer (`HmiRenderer`), glyb/FreeType
    + HarfBuzz text atlas, optional SDL2 windowed swapchain
    (`TETHER_HMI_SDL2`)
  - `HmiWidgets.hpp` — widget scene builders (mirror of `widgets.ts`)
  - `HmiAuto.hpp/.cpp` — catalog→screen auto-generation (mirror of
    `autoscreen.ts`)
  - `hmi_msdf_stub.cpp` — stub for glyb's unused MSDF renderer vtable
- `apps/` — CLIs: `hmi_vulkan` (scene JSON→PPM), `hmi_remote`
  (Tether IO live client), `hmi_font_metrics` (→ `font-atlas.ts`)
- `dependencies/glyb` — glyb submodule (pinned; fork at
  github.com/ulikoehler/glyb). Init with
  `git submodule update --init dependencies/glyb` then
  `git -C dependencies/glyb submodule update --init third_party/glm` —
  only glm is needed; the other ten third_party submodules are unused.

## Build & test

```bash
cmake --preset default           # CMakePresets.json: default /
                                 # tether-build / tether-install
cmake --build build -j8          # ≤ -j8, limited RAM
./build/bin/hmi_vulkan scene.json out.ppm --scale 2 --font /path/to.ttf
```

- Presets pick the Tether package: `default` auto-detects
  `../Tether/build` → `$TETHER_DIR` → installed package;
  `tether-build` pins `../Tether/build`; `tether-install` pins
  `~/.local/tether`.
- `CMakeLists.txt` bootstraps `TetherModule.cmake` — the module helper
  shipped by Tether (`cmake/TetherModule.cmake` in the Tether source
  tree, `${Tether_DIR}/TetherModule.cmake` in its package). It provides
  `tether_module_setup()` (C++23, `bin/`/`lib/` output dirs, ccache),
  `tether_pick_variants()` (shared/static target pick), `tether_pkg_check()`
  and `tether_lib_dir()` (BUILD_RPATH probe for imported Tether libs).
  New Tether modules should reuse this pattern — see the header comment
  in `Tether/cmake/TetherModule.cmake` for the canonical bootstrap.
- Deps are optional and silently degrade: without freetype2/harfbuzz/
  libpng/vulkan/shaderc only `hmi_font_metrics` builds; without SDL2
  windowed mode is disabled; without Tether `hmi_remote` is skipped.
- `hmi_remote` needs `find_package(Tether)`. A sibling `../Tether/build`
  is auto-detected (Tether exports targets into its build tree); an
  installed package works via `-DTether_DIR=<prefix>/lib/cmake/Tether`
  or the `tether-install` preset.
  Installed Tether shared libs carry `$ORIGIN` rpath, so transitive
  deps (slipspeed/automation/common) resolve on their own.
- No test suite in this repo. Parity coverage lives in TetherWebUI:
  `src/hmi/parity.test.ts` (vitest) diffs SVG vs `hmi_vulkan` pixels;
  locate the binary via `HMI_VULKAN_BIN` or the `../TetherHMI/build/bin`
  sibling default.

## Regenerating font-atlas.ts

`TetherWebUI/src/hmi/font-atlas.ts` is generated — do not edit by hand:

```bash
./build/bin/hmi_font_metrics ../TetherWebUI/src/hmi/font-atlas.ts
```

Requires DejaVu Sans Mono at
`/usr/share/fonts/truetype/dejavu/DejaVuSansMono.ttf` (pass a font path
as argv[2] otherwise). Web (`hmiTextWidth`) and native text anchoring
must use the same glyb/HarfBuzz advances or the parity test breaks.

## Mirror discipline

`HmiScene.hpp`, `HmiWidgets.hpp`, `HmiAuto.*` are hand-mirrors of
TetherWebUI `src/hmi/{scene,widgets,autoscreen}.ts`. Any IR/widget/
auto-screen change must land in BOTH repos; the parity test and the
scene-JSON contract are the guard rails. The C++ builders emit the
same JSON document shape — keep op names/fields identical.
