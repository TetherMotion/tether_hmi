# TetherHMI — native HMI client for the TetherWebUI scene IR.
#
# Renders the shared HMI scene document (TetherWebUI/src/hmi/scene.ts:
# rect/line/path/text ops) through a native Vulkan backend, so native
# widgets produce views identical to the web SVG backend. Text uses the
# glyb glyph engine (FreeType rasterization + HarfBuzz shaping), the same
# engine VolcanoPlot uses.
#
# Apps:
#   hmi_vulkan       scene JSON → offscreen PPM (headless/lavapipe)
#   hmi_remote       live Tether IO client → auto/authored screen → frames
#   hmi_font_metrics glyb/HarfBuzz advance metrics → TS module for TetherWebUI
#
# System deps (pkg-config): freetype2, harfbuzz, libpng, vulkan, shaderc.
# Optional: sdl2 (windowed swapchain backend), Tether package (hmi_remote).

cmake_minimum_required(VERSION 3.24)
project(tether_hmi VERSION 0.1.0 LANGUAGES CXX)

# --- Tether module bootstrap -------------------------------------------------
# TetherModule.cmake ships in the Tether source tree (cmake/) and inside
# the Tether package (${Tether_DIR}/TetherModule.cmake — identical path in
# build-tree and install layouts). Prefer the sibling source copy: it
# works even before Tether itself is configured or built.
set(_tether_module_cmake "")
foreach(_cand IN ITEMS "${CMAKE_CURRENT_SOURCE_DIR}/../Tether/cmake/TetherModule.cmake")
    if(EXISTS "${_cand}")
        set(_tether_module_cmake "${_cand}")
    endif()
endforeach()
if(NOT _tether_module_cmake)
    if(NOT Tether_DIR)
        foreach(_d IN ITEMS "$ENV{TETHER_DIR}"
                             "${CMAKE_CURRENT_SOURCE_DIR}/../Tether/build")
            if(EXISTS "${_d}/TetherConfig.cmake")
                set(Tether_DIR "${_d}")
            endif()
        endforeach()
    endif()
    find_package(Tether QUIET)
    if(Tether_FOUND)
        set(_tether_module_cmake "${Tether_DIR}/TetherModule.cmake")
    endif()
endif()
if(_tether_module_cmake AND EXISTS "${_tether_module_cmake}")
    include("${_tether_module_cmake}")
    tether_module_setup()
else()
    # no Tether checkout/package around — degraded standalone build
    # (hmi_vulkan + hmi_font_metrics still work; hmi_remote is skipped)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
    set(CMAKE_CXX_EXTENSIONS OFF)
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
endif()

include(GNUInstallDirs)

find_package(PkgConfig QUIET)
find_package(Threads QUIET)
if(PkgConfig_FOUND)
    pkg_check_modules(HMI_FT   QUIET freetype2)
    pkg_check_modules(HMI_HB   QUIET harfbuzz)
    pkg_check_modules(HMI_PNG  QUIET libpng)
    pkg_check_modules(HMI_VK   QUIET vulkan)
    pkg_check_modules(HMI_SHDC QUIET shaderc)
    # optional: SDL2 windowed swapchain backend for hmi_remote --window
    pkg_check_modules(HMI_SDL2 QUIET sdl2)
endif()

set(GLYB_DIR "${CMAKE_CURRENT_SOURCE_DIR}/dependencies/glyb")
if(NOT EXISTS "${GLYB_DIR}/src/font.cc")
    message(FATAL_ERROR
        "glyb submodule not checked out at ${GLYB_DIR}; "
        "run: git submodule update --init dependencies/glyb && "
        "git -C dependencies/glyb submodule update --init third_party/glm")
endif()

# ---------------------------------------------------------------------------
# glyb text stack — the subset of glyb sources the HMI renderer needs
# (same set Tether's examples built as tether_glyb_hmi), plus the MSDF
# vtable stub.
# ---------------------------------------------------------------------------
add_library(tether_hmi_glyb STATIC
    ${GLYB_DIR}/src/binpack.cc
    ${GLYB_DIR}/src/file.cc
    ${GLYB_DIR}/src/font.cc
    ${GLYB_DIR}/src/glyph.cc
    ${GLYB_DIR}/src/image.cc
    ${GLYB_DIR}/src/logger.cc
    ${GLYB_DIR}/src/utf8.cc
    src/hmi_msdf_stub.cpp)
target_include_directories(tether_hmi_glyb PUBLIC
    ${GLYB_DIR}/src
    ${GLYB_DIR}/third_party/glm
    ${GLYB_DIR}/third_party/msdfgen
    ${HMI_FT_INCLUDE_DIRS} ${HMI_HB_INCLUDE_DIRS} ${HMI_PNG_INCLUDE_DIRS})
target_link_libraries(tether_hmi_glyb PUBLIC
    ${HMI_FT_LIBRARIES} ${HMI_HB_LIBRARIES} ${HMI_PNG_LIBRARIES}
    Threads::Threads)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(tether_hmi_glyb PRIVATE -w)
endif()

# ---------------------------------------------------------------------------
# Scene + Vulkan backend (shared by hmi_vulkan and hmi_remote)
# ---------------------------------------------------------------------------
set(HMI_HAVE_RENDERER OFF)
if(HMI_FT_FOUND AND HMI_HB_FOUND AND HMI_PNG_FOUND AND Threads_FOUND
   AND HMI_VK_FOUND AND HMI_SHDC_FOUND)
    set(HMI_HAVE_RENDERER ON)

    add_library(tether_hmi STATIC
        src/HmiVulkan.cpp
        src/HmiAuto.cpp)
    target_include_directories(tether_hmi PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(tether_hmi PUBLIC tether_hmi_glyb)
    target_link_libraries(tether_hmi PRIVATE
        ${HMI_VK_LIBRARIES} ${HMI_SHDC_LIBRARIES})
    target_include_directories(tether_hmi PRIVATE
        ${HMI_VK_INCLUDE_DIRS} ${HMI_SHDC_INCLUDE_DIRS})
    if(HMI_SDL2_FOUND)
        target_compile_definitions(tether_hmi PRIVATE TETHER_HMI_SDL2)
        target_link_libraries(tether_hmi PRIVATE ${HMI_SDL2_LIBRARIES})
        target_include_directories(tether_hmi PRIVATE ${HMI_SDL2_INCLUDE_DIRS})
        message(STATUS "SDL2 found; hmi windowed mode enabled")
    else()
        message(STATUS "SDL2 not found; hmi windowed mode disabled")
    endif()
    if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
        target_compile_options(tether_hmi PRIVATE -w)
    endif()

    # scene JSON → offscreen PPM (headless, runs under Mesa lavapipe)
    add_executable(hmi_vulkan apps/hmi_vulkan.cpp)
    target_link_libraries(hmi_vulkan PRIVATE tether_hmi)
    target_include_directories(hmi_vulkan PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)

    # remote live HMI over Tether IO — needs the Tether package.
    # Resolution: -DTether_DIR / $TETHER_DIR / ../Tether/build (sibling
    # build tree) / installed package via CMAKE_PREFIX_PATH.
    if(NOT Tether_FOUND)
        if(NOT Tether_DIR)
            foreach(_d IN ITEMS "$ENV{TETHER_DIR}"
                                 "${CMAKE_CURRENT_SOURCE_DIR}/../Tether/build")
                if(EXISTS "${_d}/TetherConfig.cmake")
                    set(Tether_DIR "${_d}")
                endif()
            endforeach()
        endif()
        find_package(Tether QUIET)
    endif()
    if(Tether_FOUND)
        include("${Tether_DIR}/TetherModule.cmake")
        tether_pick_variants(TETHER_HMI_IO tether_io_protocol tether_common)
        add_executable(hmi_remote apps/hmi_remote.cpp)
        target_link_libraries(hmi_remote PRIVATE
            tether_hmi ${TETHER_HMI_IO} Threads::Threads)
        target_include_directories(hmi_remote PRIVATE
            ${CMAKE_CURRENT_SOURCE_DIR}/src)
        # imported Tether shared libs live outside the build tree —
        # point the runtime linker at them so build/bin/hmi_remote runs.
        tether_lib_dir(_tether_lib_dir)
        if(_tether_lib_dir)
            set_target_properties(hmi_remote PROPERTIES
                BUILD_RPATH "${_tether_lib_dir}")
        endif()
    else()
        message(STATUS "Tether package not found; skipping hmi_remote "
                       "(sibling ../Tether/build or -DTether_DIR=<pkg dir>)")
    endif()
else()
    message(STATUS "freetype2/harfbuzz/libpng/vulkan/shaderc not all found; "
                   "building hmi_font_metrics only")
endif()

# ---------------------------------------------------------------------------
# glyb/HarfBuzz advance metrics → TypeScript module consumed by
# TetherWebUI's scene→SVG text layout (identical positioning).
# ---------------------------------------------------------------------------
add_executable(hmi_font_metrics apps/hmi_font_metrics.cpp)
target_link_libraries(hmi_font_metrics PRIVATE tether_hmi_glyb)

# ---------------------------------------------------------------------------
# Summary
# ---------------------------------------------------------------------------
message(STATUS "")
message(STATUS "tether_hmi configuration:")
message(STATUS "  renderer (vulkan/shaderc): ${HMI_HAVE_RENDERER}")
message(STATUS "  SDL2 windowed backend:      ${HMI_SDL2_FOUND}")
message(STATUS "  Tether package (hmi_remote): ${Tether_FOUND}")
