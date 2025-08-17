# CMake minimum version
cmake_minimum_required (VERSION 3.1)

# Project Infomation
project( STM32_PUL_WHILE )
enable_language(ASM)
enable_language(C)

# Reset output path
set (EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR}/bin)
set (LIBRARY_OUTPUT_PATH ${CMAKE_BINARY_DIR}/lib)

# STDLIB
set (CMAKE_SHARED_LIBRARY_LINK_C_FLAGS)

# Set include path
include_directories (C:\Users\hz_le\Desktop\PulseCtrl\APP)
include_directories (C:\Users\hz_le\Desktop\PulseCtrl\BSP)
include_directories (C:\Users\hz_le\Desktop\PulseCtrl\CMSIS)
include_directories (C:\Users\hz_le\Desktop\PulseCtrl\LIB\STM32F10x_StdPeriph_Lib_V3.5.0\inc)
include_directories (C:\Users\hz_le\Desktop\PulseCtrl\DRIVERS)

# The need build source path and build all files
set (SRC_FILE0 C:\Users\hz_le\Desktop\PulseCtrl\APP\main.c)
set (SRC_FILE1 C:\Users\hz_le\Desktop\PulseCtrl\APP\stm32f10x_conf.h)
set (SRC_FILE2 C:\Users\hz_le\Desktop\PulseCtrl\APP\stm32f10x_it.c)
set (SRC_FILE3 C:\Users\hz_le\Desktop\PulseCtrl\BSP\board.c)
set (SRC_FILE4 C:\Users\hz_le\Desktop\PulseCtrl\BSP\board.h)
set (SRC_FILE5 C:\Users\hz_le\Desktop\PulseCtrl\CMSIS\core_cm3.c)
set (SRC_FILE6 C:\Users\hz_le\Desktop\PulseCtrl\CMSIS\system_stm32f10x.c)
set (SRC_FILE7 C:\Users\hz_le\Desktop\PulseCtrl\DRIVERS\delay.c)
set (SRC_FILE8 C:\Users\hz_le\Desktop\PulseCtrl\DRIVERS\delay.h)
set (SRC_FILE9 C:\Users\hz_le\Desktop\PulseCtrl\LIB\STM32F10x_StdPeriph_Lib_V3.5.0\src\stm32f10x_gpio.c)
set (SRC_FILE10 C:\Users\hz_le\Desktop\PulseCtrl\LIB\STM32F10x_StdPeriph_Lib_V3.5.0\src\stm32f10x_rcc.c)


set(CROSS_TARGET_TRIPLET "arm-none-eabi-")

# CC AR LD AS
set(CMAKE_C_COMPILER "${CROSS_TARGET_TRIPLET}gcc")
set(CMAKE_ASM_COMPILER "${CROSS_TARGET_TRIPLET}gcc")

# CFLAGS
set (CMAKE_C_FLAGS "-g -Wextra -Wshadow -Wimplicit-function-declaration -Wredundant-decls -Wmissing-prototypes -Wstrict-prototypes -fno-common -ffunction-sections -fdata-sections -MD -Wall -Wundef -mthumb -mcpu=cortex-m3 " CACHE INTERNAL "c compiler flags")
set (CMAKE_C_FLAGS "${CMAKE_C_FLAGS}  -D USE_STDPERIPH_DRIVER ")

# CXXFLAGS
set (CMAKE_CXX_FLAGS "-Wextra -Wshadow -Wredundant-decls  -Weffc++ -fno-common -ffunction-sections -fdata-sections -MD -Wall -Wundef -mthumb -mcpu=cortex-m3 " CACHE INTERNAL "cxx compiler flags")

# ASMFLAGS
set (CMAKE_ASM_FLAGS "-g -mthumb -mcpu=cortex-m3 " CACHE INTERNAL "asm compiler flags")

# LDFLAGS
set (CMAKE_EXE_LINKER_FLAGS "-g -Wl,--gc-sections -Wl,-Map=STM32_PUL_WHILE.map -mthumb -mcpu=cortex-m3 " CACHE INTERNAL "executable linker flags")
set (CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -T ${CMAKE_SOURCE_DIR}/STM32FLASH.ld -L ")


# Generate the target
add_executable (${CMAKE_PROJECT_NAME}.elf  ${SRC_FILE0}  ${SRC_FILE1}  ${SRC_FILE2}  ${SRC_FILE3}  ${SRC_FILE4}  ${SRC_FILE5}  ${SRC_FILE6}  ${SRC_FILE7}  ${SRC_FILE8}  ${SRC_FILE9}  ${SRC_FILE10} )

# Link the library to the target
target_link_libraries (${CMAKE_PROJECT_NAME}.elf )

# Generate the binary file
add_custom_target (${CMAKE_PROJECT_NAME}.bin ALL arm-none-eabi-objcopy -Obinary "${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.elf" "${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.bin" DEPENDS ${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.elf)

# Generate the hex file
add_custom_target (${CMAKE_PROJECT_NAME}.hex ALL arm-none-eabi-objcopy -Oihex "${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.elf" "${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.hex" DEPENDS ${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.elf)

# Echo the size Infomation
add_custom_target (size ALL arm-none-eabi-size "${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.elf" DEPENDS ${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.elf)

# Make flash to the board by st-link
add_custom_target (flash COMMAND st-flash write ${EXECUTABLE_OUTPUT_PATH}/${CMAKE_PROJECT_NAME}.bin 0x8000000)

# Make clean-all
add_custom_target (clean-all COMMAND rm -rf ${CMAKE_BINARY_DIR}/*)