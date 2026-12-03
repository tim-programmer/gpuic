cmake_minimum_required(VERSION 3.20)
project(gpuic VERSION 0.1.0 LANGUAGES C)

# The C++ layer (include/gpuic/gpuic.hpp) is header only; building its example and test needs a C++20 compiler.
include(CheckLanguage)
check_language(CXX)
if(CMAKE_CXX_COMPILER)
  enable_language(CXX)
  set(GPUIC_HAVE_CXX ON)
endif()

# Warnings: GCC/Clang style on those, MSVC style on MSVC.
if(MSVC)
  set(GPUIC_WARNING_FLAGS /W4)
else()
  set(GPUIC_WARNING_FLAGS -Wall -Wextra -Wno-unused-parameter)
endif()

# Examples, tests and install rules default to on only when gpuic is the top
# level project, so add_subdirectory()/FetchContent users get just the library.
if(CMAKE_VERSION VERSION_GREATER_EQUAL 3.21)
  set(_gpuic_top ${PROJECT_IS_TOP_LEVEL})
elseif(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  set(_gpuic_top ON)
else()
  set(_gpuic_top OFF)
endif()
# What the sources, tests and examples ask of the Windows C library: M_PI, and no warnings about strdup or fopen.
set(GPUIC_WIN32_DEFINITIONS _USE_MATH_DEFINES _CRT_SECURE_NO_WARNINGS _CRT_NONSTDC_NO_WARNINGS)
option(GPUIC_BUILD_EXAMPLES "Build the example programs" ${_gpuic_top})
option(GPUIC_BUILD_CLAP_EXAMPLE "Build examples/clap_view.c, a CLAP plugin whose editor is a gpuic view (fetches the CLAP headers)" OFF)
if(GPUIC_BUILD_CLAP_EXAMPLE)
  set(CMAKE_POSITION_INDEPENDENT_CODE ON)   # a plugin is a shared library: gpuic and what it links go into it
endif()
option(GPUIC_BUILD_TESTS "Build and register the tests" ${_gpuic_top})
option(GPUIC_INSTALL "Generate install rules" ${_gpuic_top})
option(GPUIC_SANITIZE "Build with AddressSanitizer and UndefinedBehaviorSanitizer; any undefined behavior ends the program (GCC or clang)" OFF)
if(GPUIC_SANITIZE)
  add_compile_options(-fsanitize=address,undefined -fno-sanitize-recover=undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address,undefined)
endif()
set(_gpuic_test_env "GPUIC_FONT_CACHE=${CMAKE_CURRENT_BINARY_DIR}/font-scan-cache;GPUIC_LCD=off")
if(GPUIC_SANITIZE)   # (leaks off: the GL driver leaves a few bytes in every windowed test; the C++ tests link the sanitizer runtime late)
  list(APPEND _gpuic_test_env "ASAN_OPTIONS=detect_leaks=0:verify_asan_link_order=0" "UBSAN_OPTIONS=print_stacktrace=1")
endif()

if(_gpuic_top)
  set(CMAKE_C_STANDARD 11)
  set(CMAKE_CXX_STANDARD 20)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
  set(CMAKE_CXX_EXTENSIONS ON)   # (gnu++20: the C macros use compound literals)
  set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
  if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE RelWithDebInfo)
  endif()
endif()

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(GNUInstallDirs)
include(GpuicDependencies)
find_package(Threads REQUIRED)

add_library(gpuic
  src/anim.c
  src/gfx.c
  src/image.c
  src/svg.c
  src/svgx.c
  src/svgfx.c
  src/curve.c
  src/app.c
  src/arena.c
  src/colr.c
  src/coro.c
  src/element.c
  src/dialog.c
  src/exec.c
  src/folders.c
  src/fswatch.c
  src/input.c
  src/layout.c
  src/observe.c
  src/paint.c
  src/render_gl.c
  src/render_vk.c
  src/scroll.c
  src/text_input.c
  src/text.c
  src/views.c
  src/vlist.c)
add_library(gpuic::gpuic ALIAS gpuic)
if(GPUIC_PLATFORM STREQUAL "wayland")   # (the protocols' code is made by tools/gen_wayland.sh and committed)
  target_sources(gpuic PRIVATE src/platform_wayland.c src/wayland/xdg-shell.c src/wayland/xdg-decoration-unstable-v1.c src/wayland/text-input-unstable-v3.c
    src/wayland/fractional-scale-v1.c src/wayland/viewporter.c src/wayland/primary-selection-unstable-v1.c src/wayland/cursor-shape-v1.c src/wayland/tablet-v2.c
    src/wayland/xdg-foreign-unstable-v2.c)
  target_compile_definitions(gpuic PRIVATE GPUIC_PLATFORM_WAYLAND)
else()
  target_sources(gpuic PRIVATE src/platform_sdl.c)
endif()
# The Vulkan renderer needs only the Vulkan headers to build (the loader is found at run time, through SDL): where they are not on the include
# path (the Vulkan SDK on Windows), they are looked for; without them render_vk.c builds a stub and GPUIC_RENDERER=vulkan says so.
find_path(GPUIC_VULKAN_INCLUDE vulkan/vulkan.h HINTS $ENV{VULKAN_SDK}/Include $ENV{VULKAN_SDK}/include)
if(GPUIC_VULKAN_INCLUDE)
  target_include_directories(gpuic PRIVATE ${GPUIC_VULKAN_INCLUDE})
endif()
set_target_properties(gpuic PROPERTIES
  C_STANDARD 11             # builder macros rely on __VA_OPT__ (gcc/clang)
  C_STANDARD_REQUIRED ON
  VERSION ${PROJECT_VERSION})
target_include_directories(gpuic
  PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include> $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
  PRIVATE src)
target_compile_options(gpuic PRIVATE ${GPUIC_WARNING_FLAGS})
target_compile_features(gpuic PUBLIC c_std_11)   # the public builder macros use __VA_OPT__
# The public header includes only the C library, so the dependencies stay private.
# An installed gpuic finds the same dependencies again in its gpuicConfig.cmake.
target_link_libraries(gpuic
  PRIVATE $<BUILD_INTERFACE:gpuic_deps> $<INSTALL_INTERFACE:gpuic_installed_deps>
  PUBLIC Threads::Threads)
if(NOT WIN32)
  target_link_libraries(gpuic PUBLIC m)
else()
  target_link_libraries(gpuic PUBLIC ws2_32)   # descriptor watching: sockets (WSAPoll)
endif()
if(GPUIC_USES_FONTCONFIG)
  target_compile_definitions(gpuic PRIVATE GPUIC_HAVE_FONTCONFIG)
endif()
if(MSVC)
  # The builder macros in the public header need the conforming preprocessor (__VA_OPT__), which C++ does not turn on by
  # itself; the sources are UTF-8.
  target_compile_options(gpuic PUBLIC /Zc:preprocessor PRIVATE /utf-8)
endif()
if(WIN32)
  target_compile_definitions(gpuic PRIVATE ${GPUIC_WIN32_DEFINITIONS})
endif()

# The C++ layer: link gpuic::cpp for C++20 and the header.
add_library(gpuic_cpp INTERFACE)
add_library(gpuic::cpp ALIAS gpuic_cpp)
target_link_libraries(gpuic_cpp INTERFACE gpuic)
target_compile_features(gpuic_cpp INTERFACE cxx_std_20)
set_target_properties(gpuic_cpp PROPERTIES EXPORT_NAME cpp)

if(GPUIC_BUILD_CLAP_EXAMPLE AND GPUIC_PLATFORM STREQUAL "wayland")
  message(FATAL_ERROR "gpuic: the CLAP example opens its editor inside the host's window, which needs GPUIC_PLATFORM=sdl (X11)")
endif()
if(GPUIC_BUILD_CLAP_EXAMPLE)
  include(FetchContent)
  FetchContent_Declare(gpuic_clap
    URL https://github.com/free-audio/clap/archive/refs/tags/1.2.9.tar.gz
    URL_HASH SHA256=0241a9b7b3a3156c780484231885ee0ffa13fe3ff41acfcf3a32c63715926e48
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE
    SOURCE_SUBDIR _headers_only)   # (its headers only: none of its own targets or install rules)
  FetchContent_MakeAvailable(gpuic_clap)
  add_library(clap_view MODULE examples/clap_view.c)
  target_include_directories(clap_view PRIVATE ${gpuic_clap_SOURCE_DIR}/include)
  target_link_libraries(clap_view PRIVATE gpuic)
  set_target_properties(clap_view PROPERTIES PREFIX "" SUFFIX ".clap" C_VISIBILITY_PRESET hidden)
  if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    target_link_options(clap_view PRIVATE -Wl,--exclude-libs,ALL)   # what it links stays inside it: another plugin may bring its own SDL
  endif()
  target_compile_options(clap_view PRIVATE ${GPUIC_WARNING_FLAGS})
  if(WIN32)
    target_compile_definitions(clap_view PRIVATE ${GPUIC_WIN32_DEFINITIONS})
  endif()
endif()

if(GPUIC_BUILD_EXAMPLES)
  set(_gpuic_examples counter form scroll list async inputs bidi observe animate fonts gradients images svg custom_draw fd)
  foreach(example IN LISTS _gpuic_examples)
    add_executable(${example} examples/${example}.c)
    target_link_libraries(${example} PRIVATE gpuic)
    if(WIN32)
      target_compile_definitions(${example} PRIVATE ${GPUIC_WIN32_DEFINITIONS})
    endif()
    target_compile_options(${example} PRIVATE ${GPUIC_WARNING_FLAGS})
  endforeach()
  if(GPUIC_HAVE_CXX)
    add_executable(counter_cpp examples/counter_cpp.cpp)
    target_link_libraries(counter_cpp PRIVATE gpuic::cpp)
    target_compile_options(counter_cpp PRIVATE ${GPUIC_WARNING_FLAGS})
  endif()
endif()

if(GPUIC_BUILD_TESTS)
  enable_testing()
  # exec_test, fd_test, anim_test, window_test, autohide_test, close_test, fonts_test, lcd_test, input_test, list_test, observe_test and views_test open a window and need a display; the others do not.
  add_executable(cables_bench tests/cables_bench.c)   # not a test: a measurement (needs a display)
  target_link_libraries(cables_bench PRIVATE gpuic gpuic_deps)
  # On Windows every test starts with tests/compat.h (setenv, usleep).
  if(MSVC)
    set(_gpuic_test_compat "/FI${CMAKE_CURRENT_SOURCE_DIR}/tests/compat.h")
  else()
    set(_gpuic_test_compat -include "${CMAKE_CURRENT_SOURCE_DIR}/tests/compat.h")
  endif()
  # Every test runs a second time drawn with Vulkan where this machine has a Vulkan device (vulkaninfo finds one)
  if(NOT DEFINED GPUIC_TEST_VULKAN)
    find_program(_gpuic_vulkaninfo vulkaninfo)
    set(_gpuic_has_vk OFF)
    if(_gpuic_vulkaninfo AND NOT CMAKE_CROSSCOMPILING)
      execute_process(COMMAND ${_gpuic_vulkaninfo} --summary RESULT_VARIABLE _gpuic_vk_rc OUTPUT_VARIABLE _gpuic_vk_out ERROR_QUIET)
      if(_gpuic_vk_rc EQUAL 0 AND _gpuic_vk_out MATCHES "deviceName")
        set(_gpuic_has_vk ON)
      endif()
    endif()
    option(GPUIC_TEST_VULKAN "Run every test a second time with GPUIC_RENDERER=vulkan" ${_gpuic_has_vk})
  endif()
  set(_gpuic_tests exec_test anim_test window_test autohide_test fonts_test lcd_test gfx_test gradient_test image_test svg_test svgx_test svgx2_test svgfont_test colr_test fswatch_test dialog_test box_test flex_test minwidth_test reveal_test track_test smooth_test bigdoc_test grapheme_test variations_test gamma_test touch_test sticky_test hlist_test hvlist_test border_style_test state_style_test paintshift_test cull_test host_test transform_test curve_test stroke_test xform2_test lstate_test layer_test effects_test shapes_test xform3d_test preserve3d_test owner_test textscale_test svgrelease_test pointer_test emptyview_test wheel_test shutdown_test close_test keys_test input_test ime_wrap_test dualcaret_test wrapedit_test lazywrap_test longline_test custom_test list_test vlist_test observe_test views_test)
  list(APPEND _gpuic_tests fd_test)
  if(NOT WIN32)
    list(APPEND _gpuic_tests text_test)
  endif()
  if(GPUIC_PLATFORM STREQUAL "wayland")   # (SDL's: embedding in an X11 window, and SDL's own shutdown order)
    list(REMOVE_ITEM _gpuic_tests host_test shutdown_test)
  endif()
  foreach(test IN LISTS _gpuic_tests)
    add_executable(${test} tests/${test}.c)
    if(WIN32)
      target_sources(${test} PRIVATE tests/win_crash.c)   # a crash ends the test with a message rather than hanging
    endif()
    target_link_libraries(${test} PRIVATE gpuic gpuic_deps)   # tests reach into internals and the dependency headers
    target_include_directories(${test} PRIVATE src)
    if(GPUIC_USES_FONTCONFIG)
      target_compile_definitions(${test} PRIVATE GPUIC_HAVE_FONTCONFIG)
    endif()
    target_compile_options(${test} PRIVATE ${GPUIC_WARNING_FLAGS})
    if(MSVC)
      target_compile_options(${test} PRIVATE /utf-8)
    endif()
    if(WIN32)
      target_compile_definitions(${test} PRIVATE ${GPUIC_WIN32_DEFINITIONS})
      target_compile_options(${test} PRIVATE ${_gpuic_test_compat})
    endif()
    add_test(NAME ${test} COMMAND ${test})
    # tests never touch the user's real font scan cache
    set_tests_properties(${test} PROPERTIES ENVIRONMENT "${_gpuic_test_env}")
    if(GPUIC_TEST_VULKAN)   # each again, drawn with Vulkan
      add_test(NAME ${test}_vk COMMAND ${test})
      set_tests_properties(${test}_vk PROPERTIES ENVIRONMENT "${_gpuic_test_env};GPUIC_RENDERER=vulkan")
    endif()
  endforeach()
  if(TARGET host_test)   # types real keys: a window another test opens meanwhile would take the keyboard focus
    set_tests_properties(host_test PROPERTIES RUN_SERIAL ON)
    if(GPUIC_TEST_VULKAN)
      set_tests_properties(host_test_vk PROPERTIES RUN_SERIAL ON)
    endif()
  endif()
  if(GPUIC_HAVE_CXX)
    # the C++ layer: the same interface built with the C macros and with the chain must come out identical (needs a display),
    # and the generated chain methods must be what the C header says now (does not)
    add_executable(cpp_test tests/cpp_test.cpp tests/cpp_probe.c)
    target_link_libraries(cpp_test PRIVATE gpuic::cpp gpuic_deps)
    target_include_directories(cpp_test PRIVATE src)
    if(GPUIC_USES_FONTCONFIG)
      target_compile_definitions(cpp_test PRIVATE GPUIC_HAVE_FONTCONFIG)
    endif()
    target_compile_options(cpp_test PRIVATE $<$<COMPILE_LANGUAGE:CXX>:${GPUIC_WARNING_FLAGS}>)
    add_test(NAME cpp_test COMMAND cpp_test)
    set_tests_properties(cpp_test PROPERTIES ENVIRONMENT "${_gpuic_test_env}")
    # the header and the C++ layer as ISO C++ (no compound literals): -Wpedantic -Werror
    add_executable(cpp_pedantic tests/cpp_pedantic.cpp)
    target_link_libraries(cpp_pedantic PRIVATE gpuic::cpp gpuic_deps)
    if(MSVC)
      # (no /WX until /W4 has been seen on this header with MSVC: one stray warning would stop the whole build)
      target_compile_options(cpp_pedantic PRIVATE $<$<COMPILE_LANGUAGE:CXX>:/W4 /permissive->)
    else()
      target_compile_options(cpp_pedantic PRIVATE $<$<COMPILE_LANGUAGE:CXX>:-Wall -Wextra -Wpedantic -Werror>)
    endif()
    add_test(NAME cpp_pedantic COMMAND cpp_pedantic)
    # timers, background work, coroutines, observation, text fields and loaders: every closure destroyed exactly once
    add_executable(cpp_async_test tests/cpp_async_test.cpp)
    target_link_libraries(cpp_async_test PRIVATE gpuic::cpp gpuic_deps)
    target_compile_options(cpp_async_test PRIVATE $<$<COMPILE_LANGUAGE:CXX>:${GPUIC_WARNING_FLAGS}>)
    add_test(NAME cpp_async_test COMMAND cpp_async_test)
    set_tests_properties(cpp_async_test PROPERTIES ENVIRONMENT "${_gpuic_test_env}")
    # scroll and focus handles, key bindings, actions, the clipboard
    add_executable(cpp_input_test tests/cpp_input_test.cpp tests/cpp_probe.c)
    target_link_libraries(cpp_input_test PRIVATE gpuic::cpp gpuic_deps)
    target_include_directories(cpp_input_test PRIVATE src)
    if(GPUIC_USES_FONTCONFIG)
      target_compile_definitions(cpp_input_test PRIVATE GPUIC_HAVE_FONTCONFIG)
    endif()
    target_compile_options(cpp_input_test PRIVATE $<$<COMPILE_LANGUAGE:CXX>:${GPUIC_WARNING_FLAGS}>)
    add_test(NAME cpp_input_test COMMAND cpp_input_test)
    set_tests_properties(cpp_input_test PROPERTIES ENVIRONMENT "${_gpuic_test_env}")
    if(WIN32)
      foreach(test cpp_test cpp_async_test cpp_input_test)
        target_compile_definitions(${test} PRIVATE ${GPUIC_WIN32_DEFINITIONS})
        target_compile_options(${test} PRIVATE ${_gpuic_test_compat})
        target_sources(${test} PRIVATE tests/win_crash.c)
      endforeach()
    endif()
    find_package(Python3 COMPONENTS Interpreter)
    if(Python3_FOUND)
      add_test(NAME cpp_chain_fresh COMMAND ${Python3_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/tools/gen_cpp_chain.py --check)
    endif()
  endif()
  # the grapheme tables and test strings use the Python `regex` module's Unicode properties: check them when it is there
  find_package(Python3 COMPONENTS Interpreter)
  if(Python3_FOUND)
    add_test(NAME shaders_fresh COMMAND ${Python3_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/tools/gen_shaders.py --check)   # src/shaders_*.inc made from src/shaders/
    execute_process(COMMAND ${Python3_EXECUTABLE} -c "import regex" RESULT_VARIABLE _regex_missing OUTPUT_QUIET ERROR_QUIET)
    if(NOT _regex_missing)
      add_test(NAME grapheme_data_fresh COMMAND ${Python3_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/tools/gen_grapheme.py --check)
    endif()
  endif()
endif()

if(GPUIC_INSTALL)
  if(GPUIC_FETCHED)
    # Downloaded dependencies are static libraries inside this build tree, so an
    # installed libgpuic could not name them. Install against system packages instead.
    message(STATUS "gpuic: install rules skipped (downloaded dependencies: ${GPUIC_FETCHED}); "
                   "use GPUIC_DEPENDENCIES=SYSTEM for an installable build")
  else()
    include(CMakePackageConfigHelpers)
    set(GPUIC_CONFIG_FONTCONFIG OFF)
    if(GPUIC_USES_FONTCONFIG)
      set(GPUIC_CONFIG_FONTCONFIG ON)
    endif()
    install(TARGETS gpuic gpuic_cpp EXPORT gpuicTargets
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
      RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
    install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
    install(EXPORT gpuicTargets NAMESPACE gpuic:: DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/gpuic)
    write_basic_package_version_file(${CMAKE_CURRENT_BINARY_DIR}/gpuicConfigVersion.cmake
      VERSION ${PROJECT_VERSION} COMPATIBILITY SameMajorVersion)
    configure_package_config_file(cmake/gpuicConfig.cmake.in ${CMAKE_CURRENT_BINARY_DIR}/gpuicConfig.cmake
      INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/gpuic)
    install(FILES ${CMAKE_CURRENT_BINARY_DIR}/gpuicConfig.cmake ${CMAKE_CURRENT_BINARY_DIR}/gpuicConfigVersion.cmake
      cmake/GpuicDependencies.cmake DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/gpuic)
  endif()
endif()
