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

## How to run/debug

CLion supports OpenOCD out of the box to program and debug microcontrollers. 

### Create an OpenOCD run configuration

1. Go to (**Run | Edit Configurations**)[https://www.jetbrains.com/help/clion/run-debug-configuration.html]
2. Select the **Executable binary** produces by your CMake build you want to program/debug.
3. Select the **Board config file**.
  - Click on the **Assist** button to select a preexisting development board.
  - or click on **...** button to select your own [configuration file](https://openocd.org/doc/html/Config-File-Guidelines.html).
4. Click on **Apply** to create the configuration.