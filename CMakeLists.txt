#
# Copyright (C) 2022-2025 Intel Corporation
#
# SPDX-License-Identifier: MIT
#

cmake_minimum_required(VERSION 3.16 FATAL_ERROR)
if(POLICY CMP0091)
    # Use legacy MSVC runtime library flags
    cmake_policy(SET CMP0091 OLD)
endif()

project(ComputeBenchmarks)

file(READ ".branch" BRANCH_TYPE)
string(STRIP "${BRANCH_TYPE}" BRANCH_TYPE)
set(BRANCH_DIR_SUFFIX "/${BRANCH_TYPE}")
list(APPEND BRANCH_DIR_LIST "/")
if(NOT "${BRANCH_TYPE}" STREQUAL "")
  list(APPEND BRANCH_DIR_LIST "/${BRANCH_TYPE}/")
  set(BRANCH_DIR_SUFFIX "${BRANCH_DIR_SUFFIX}/")
endif()

include(CMakeOptions.cmake)
include(CheckSymbolExists)
set(PREDEFINED_TARGETS_FOLDER "CustomTargets")
set_property(GLOBAL PROPERTY USE_FOLDERS ON)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Enable exporting a compile_commands.json for builds for use with clangd etc.
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(${BRANCH_TYPE}/CustomConfig.cmake OPTIONAL)

# Enable MT Compilation in VisualStudio
if (MSVC)
    add_compile_options($<$<CXX_COMPILER_ID:MSVC>:/MP>)
    set(CMAKE_CXX_STANDARD_LIBRARIES "delayimp.lib")
    set(CMAKE_CXX_STANDARD_LIBRARIES "${CMAKE_CXX_STANDARD_LIBRARIES} winmm.lib")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /DELAYLOAD:OpenCL.dll")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /DELAYLOAD:ze_loader.dll")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /ignore:4199")
endif()

# Disable generating manifest
if (MSVC)
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /MANIFEST:NO")
endif()

# Load dependencies
if(NOT EXISTS third_party/googletest/CMakeLists.txt)
    execute_process(COMMAND git submodule update --init --recursive
                    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR})
endif()

# Produce version string
string(TIMESTAMP versionDate "%Y%m%d")
execute_process (COMMAND git log -1 --format=%h
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
    OUTPUT_VARIABLE versionCommit
    OUTPUT_STRIP_TRAILING_WHITESPACE
)
set(BENCHMARK_VERSION "${versionDate}_${VERSION_INDEX}_${versionCommit}")

# Publish build additional handling
if(BUILD_FOR_PUBLISHING)
    # Only publish release builds
    message(STATUS "Overriding build type to Release")
    set(CMAKE_CONFIGURATION_TYPES Release)
    set(CMAKE_BUILD_TYPE Release)

    file(WRITE ${OUTPUT_DIR}/version.txt ${BENCHMARK_VERSION})
    message(STATUS "Version ${BENCHMARK_VERSION} written to version.txt")
endif()

# ccache
option(CCACHE_ALLOWED "allow use of ccache" TRUE)
find_program(CCACHE_EXE_FOUND ccache)
if(CCACHE_EXE_FOUND AND CCACHE_ALLOWED)
    message(STATUS "Found ccache: ${CCACHE_EXE_FOUND}")
    set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
    set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache)
endif()

# Gtest
if(MSVC)
    # link dynamically to avoid issues on msvc
    set(gtest_force_shared_crt ON CACHE BOOL "")
    set(BUILD_SHARED_LIBS ON CACHE BOOL "")
else()
    set(gtest_force_shared_crt OFF CACHE BOOL "")
    set(BUILD_SHARED_LIBS ON CACHE BOOL "")
endif()
set(BUILD_GMOCK OFF CACHE BOOL "")
add_subdirectory(third_party/googletest)
if (MSVC)
    set_target_properties(gtest_main PROPERTIES FOLDER framework)
    set_target_properties(gtest PROPERTIES
        FOLDER framework
        LIBRARY_OUTPUT_DIRECTORY "${OUTPUT_DIR}"
        RUNTIME_OUTPUT_DIRECTORY "${OUTPUT_DIR}"
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
    )
endif()

# Benchmark
if(MSVC)
    set(CMAKE_CXX_FLAGS_RELWITHDEBINFO "${CMAKE_CXX_FLAGS_DEBUG} /MT")
    set(CMAKE_CXX_FLAGS_MINSIZEREL "${CMAKE_CXX_FLAGS_DEBUG} /MT")
    set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} /MT")
    set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} /MTd")
endif()

# Compiler proxy for SYCL
if(BUILD_SYCL)
    find_package(SYCL)
    if(SYCL_FOUND)
        if(SYCL_PROXY)
            set(CMAKE_CXX_COMPILER_LAUNCHER "${CMAKE_COMMAND}" "-P" "${SYCL_PROXY}" "--" CACHE STRING "" FORCE)
            set(CMAKE_CXX_LINKER_LAUNCHER "${CMAKE_COMMAND}" "-P" "${SYCL_PROXY}" "--" CACHE STRING "" FORCE)
        endif()
    endif()
endif()

if(BUILD_OMP)
    set(CMAKE_CXX_COMPILER "icpx" CACHE STRING "Compiler for OpenMP")
endif()

if(BUILD_MPI)
    find_package(MPI)
endif()

check_symbol_exists(SYS_pidfd_getfd "sys/syscall.h" HAVE_SYS_PIDFD_GETFD)
check_symbol_exists(SYS_pidfd_open "sys/syscall.h" HAVE_SYS_PIDFD_OPEN)

include(${CMAKE_MODULE_PATH}/CopyKernels.cmake)

if(CMAKE_SYSTEM_PROCESSOR MATCHES "ARM64")
    find_package(Git REQUIRED)

    include(FetchContent)

    set(SSE2NEON_REPO "https://github.com/DLTcollab/sse2neon" CACHE STRING "sse2neon URL")
    set(SSE2NEON_TAG "v1.9.1" CACHE STRING "sse2neon tag")

    set(PATCH_FILE ${CMAKE_CURRENT_SOURCE_DIR}/patches/sse2neon.patch)

    FetchContent_Declare(sse2neon
        GIT_REPOSITORY ${SSE2NEON_REPO}
        GIT_TAG ${SSE2NEON_TAG}
        PATCH_COMMAND ${GIT_EXECUTABLE} apply --reverse --check ${PATCH_FILE}
            || ${GIT_EXECUTABLE} apply ${PATCH_FILE}
        CONFIGURE_COMMAND ""
        BUILD_COMMAND ""
    )

    FetchContent_MakeAvailable(sse2neon)

    add_library(sse2neon INTERFACE)
    target_include_directories(sse2neon INTERFACE ${sse2neon_SOURCE_DIR})
endif()

add_subdirectory(source)
set_directory_properties(PROPERTIES VS_STARTUP_PROJECT ulls_benchmark_ocl)
