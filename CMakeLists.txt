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

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(GNUInstallDirs)

# binaries land in build/bin/ (matches the TetherWebUI parity-test default)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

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
    # Auto-detect a sibling Tether build tree (../Tether/build exports
    # TetherTargets.cmake since the build-tree export was added); an
    # installed package also works via -DTether_DIR=<prefix>/lib/cmake/Tether.
    if(NOT Tether_DIR AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../Tether/build/TetherConfig.cmake")
        set(Tether_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../Tether/build")
    endif()
    find_package(Tether QUIET)
    if(Tether_FOUND)
        # exported targets are the real (non-alias) variant names;
        # pick whichever flavor the Tether build produced.
        foreach(_base IN ITEMS tether_io_protocol tether_common)
            if(TARGET Tether::${_base}_shared)
                set(TETHER_HMI_${_base} Tether::${_base}_shared)
            elseif(TARGET Tether::${_base}_static)
                set(TETHER_HMI_${_base} Tether::${_base}_static)
            else()
                message(FATAL_ERROR "Tether::${_base}_* target not found")
            endif()
        endforeach()
        add_executable(hmi_remote apps/hmi_remote.cpp)
        target_link_libraries(hmi_remote PRIVATE
            tether_hmi ${TETHER_HMI_tether_io_protocol}
            ${TETHER_HMI_tether_common} Threads::Threads)
        target_include_directories(hmi_remote PRIVATE
            ${CMAKE_CURRENT_SOURCE_DIR}/src)
        # imported Tether shared libs live outside the build tree —
        # point the runtime linker at them so build/bin/hmi_remote runs.
        # Two layouts: install <prefix>/lib/cmake/Tether -> libs in
        # <prefix>/lib; build tree <build> -> libs in <build>/lib.
        set(_tether_lib_dir "")
        foreach(_cand IN ITEMS "${Tether_DIR}/../.." "${Tether_DIR}/lib")
            file(GLOB _probe "${_cand}/libtether_common_*")
            if(_probe)
                set(_tether_lib_dir "${_cand}")
            endif()
        endforeach()
        if(_tether_lib_dir)
            cmake_path(NORMAL_PATH _tether_lib_dir)
            set_target_properties(hmi_remote PROPERTIES
                BUILD_RPATH "${_tether_lib_dir}")
        endif()
    else()
        message(STATUS "Tether package not found; skipping hmi_remote "
                       "(install Tether or pass -DTether_DIR=<prefix>/lib/cmake/Tether)")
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
