cmake_minimum_required(VERSION 3.21)
project(my_application LANGUAGES CXX)

find_package(Slint 1.19 QUIET)
if (NOT Slint_FOUND)
  include(FetchContent)
  if (NOT EXISTS "${FETCHCONTENT_BASE_DIR}/slint-src")
    message("Slint wasn't found. Downloading its source code and building it, which requires Rust and takes several minutes.")
    if (NOT CMAKE_CROSSCOMPILING AND (CMAKE_SYSTEM_NAME STREQUAL "Linux" OR MSVC)
        AND CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|AMD64|aarch64|ARM64)$")
      message("To skip this, use the prebuilt package. On Linux, it needs glibc 2.35 or newer.\n"
              "  1. Download it from the \"C++ SDK\" section of https://github.com/slint-ui/slint/releases/latest and install it.\n"
              "  2. Configure in a new build directory, with -DCMAKE_PREFIX_PATH=<directory of the package>")
    endif()
  endif()
  FetchContent_Declare(
    Slint
    GIT_REPOSITORY https://github.com/slint-ui/slint.git
    # `release/1` will auto-upgrade to the latest Slint >= 1.0.0 and < 2.0.0
    # `release/1.0` will auto-upgrade to the latest Slint >= 1.0.0 and < 1.1.0
    GIT_TAG release/1
    SOURCE_SUBDIR api/cpp
  )
  FetchContent_MakeAvailable(Slint)
endif (NOT Slint_FOUND)

if(ANDROID)
    add_library(my_application SHARED src/main.cpp)
else()
    add_executable(my_application src/main.cpp)
endif()
target_link_libraries(my_application PRIVATE Slint::Slint)
slint_target_sources(my_application .)
# On Windows, copy the Slint DLL next to the application binary so that it's found.
if (WIN32)
    add_custom_command(TARGET my_application POST_BUILD COMMAND ${CMAKE_COMMAND} -E copy $<TARGET_RUNTIME_DLLS:my_application> $<TARGET_FILE_DIR:my_application> COMMAND_EXPAND_LISTS)
endif()
