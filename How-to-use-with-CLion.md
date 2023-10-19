# How to use with CLion

This page will provided more information on how to use

## How to build

As CLion supports CMake out of the box, the configuration required to build the project is as simple as opening the project in CLion then configure the cross-compile toolchain.

### Configure the cross-compile toolchain

1. Go to **Settings | Build, Execution, Deployment | CMake**.
2. Select a [CMake profile](https://www.jetbrains.com/help/clion/cmake-profile.html)
3. Add the [CMAKE_TOOLCHAIN_FILE](https://cmake.org/cmake/help/latest/variable/CMAKE_TOOLCHAIN_FILE.html) option to the **CMake options**:
```
-DCMAKE_TOOLCHAIN_FILE=$CMakeProjectDir$/stm32-cmake/toolchain/gcc.cmake
```

## How to run