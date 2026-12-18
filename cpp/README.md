# regxmllibc

C++ implementation of the RegXML (SMPTE ST 2001-1) fragment builder.

## Prerequisites

* C++11 toolchain (C++17 for the `RegXMLDump` tool)
* RegXML metadictionaries
* [Xerces-C++](https://xerces.apache.org/xerces-c/) Version 3.1.4 (or above)
* CMake 3.16 (or above)

## Building

From this directory:

    cmake -B build -S .
    cmake --build build
    ctest --test-dir build

Alternatively, [vcpkg](https://vcpkg.io) installs the dependencies listed in
[`vcpkg.json`](vcpkg.json), e.g. on Windows:

    cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=%VCPKG_ROOT%/scripts/buildsystems/vcpkg.cmake
    cmake --build build --config Release
    ctest --test-dir build -C Release

Options:

* `-DBUILD_TESTING=OFF` to skip building the tests.

## Linking

The library can be used from CMake with `find_package(regxmllibc)` and
`target_link_libraries(... regxmllibc::regxmllibc)`.
