# How to use

This page will go through the different steps to integrate this project into your own.

## Copy the CMake scripts

All the CMake scripts required are contained into the `stm32-cmake` directory.

To get the content of this directory, you can either:
- Download a release and copy the directory to the root of your project.
- Clone the repository and copy the directory to the root of your project.

> To update to a new version, you simply need to delete the `stm32-cmake` directory and copy it again from a updated source.

## Edit your CMakeLists.txt

### Import the scripts

Add the `stm32-cmake` directory to the module path and include the main script `stm32_cmake`:

```cmake
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/stm32-cmake")
include(stm32_cmake)
```

### Configure the toolchain

Add a call to `stm32_configure_and_check_toolchain` function before `project` is defined:

```cmake
stm32_configure_and_check_toolchain()
project(${PROJECT_NAME} C CXX ASM)
```

### Download the STM32Cube software

In order to write code for the STM32 target, you will need libraries and utilities provided by STMicroelectronics as the STM32Cube software suite.

To download it, simply import the **STM32Cube** package with the name of your target MCU as component:
```cmake
find_package(STM32Cube COMPONENTS <MCU>)
```

The **STM32Cube** package do:
- Download the STM32Cube from STM Github repositories: https://github.com/STMicroelectronics/
- Export the name, the family and the series of the MCU into variables: **STM32_MCU**, **STM32_MCU_FAMILY**, **STM32_MCU_SERIES**
- Export the path to the STM32Cube directory: **stm32cube_SOURCE_DIR**

### Import the CMSIS package

```cmake
find_package(CMSIS)
```

### Import the HAL package

```cmake
find_package(HAL)
```

### Add sources from CMSIS & HAL packages

```cmake
set(SOURCE_FILES sources/main.cpp)
stm32_configure_sources(${SOURCE_FILES} SOURCE_FILES)
```

### Add linker & compile options for STM32 target

```cmake
add_executable(${PROJECT_NAME} ${SOURCE_FILES})
stm32_configure_target(${PROJECT_NAME})
```