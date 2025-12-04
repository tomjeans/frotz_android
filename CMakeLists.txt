cmake_minimum_required(VERSION 3.18.1)

project(frotz VERSION 2.44 LANGUAGES C)

# Android NDK configuration
if(ANDROID)
    # Set C standard
    set(CMAKE_C_STANDARD 99)
    set(CMAKE_C_STANDARD_REQUIRED ON)
    
    # Enable position independent code for shared libraries
    set(CMAKE_POSITION_INDEPENDENT_CODE ON)
    
    # Compiler flags
    add_compile_options(-Wall)
    add_compile_definitions(_POSIX_C_SOURCE=200809L)
    
    # For Android, we'll build as a shared library for JNI
    set(BUILD_SHARED_LIB ON)
else()
    # Non-Android configuration
    set(CMAKE_C_STANDARD 99)
    set(CMAKE_C_STANDARD_REQUIRED ON)
    add_compile_options(-Wall -g)
    add_compile_definitions(_POSIX_C_SOURCE=200809L)
endif()

# Version information
set(FROTZ_MAJOR_VERSION 2)
set(FROTZ_MINOR_VERSION 44)
set(FROTZ_VERSION "${FROTZ_MAJOR_VERSION}.${FROTZ_MINOR_VERSION}")

# Try to get git information
find_package(Git QUIET)
if(GIT_FOUND AND EXISTS "${CMAKE_SOURCE_DIR}/.git")
    execute_process(
        COMMAND ${GIT_EXECUTABLE} rev-parse --abbrev-ref HEAD
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
        OUTPUT_VARIABLE GIT_BRANCH
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
    )
    execute_process(
        COMMAND ${GIT_EXECUTABLE} rev-parse HEAD
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
        OUTPUT_VARIABLE GIT_HASH
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
    )
    execute_process(
        COMMAND ${GIT_EXECUTABLE} rev-parse --short HEAD
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
        OUTPUT_VARIABLE GIT_HASH_SHORT
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
    )
    execute_process(
        COMMAND ${GIT_EXECUTABLE} describe --abbrev=0 --tags
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
        OUTPUT_VARIABLE GIT_TAG
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
    )
else()
    set(GIT_BRANCH "none")
    set(GIT_HASH "none")
    set(GIT_HASH_SHORT "none")
    set(GIT_TAG "${FROTZ_VERSION}")
endif()

# Generate build date/time
string(TIMESTAMP BUILD_DATE_TIME "%Y%m%d.%H%M%S")

# Generate version.c
set(VERSION_C_FILE "${CMAKE_CURRENT_BINARY_DIR}/src/common/version.c")
file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/src/common")
file(WRITE ${VERSION_C_FILE}
    "#include \"frotz.h\"\n"
    "const char frotz_version[] = \"${FROTZ_VERSION}\";\n"
    "const char frotz_v_major[] = \"${FROTZ_MAJOR_VERSION}\";\n"
    "const char frotz_v_minor[] = \"${FROTZ_MINOR_VERSION}\";\n"
    "const char frotz_v_build[] = \"${BUILD_DATE_TIME}\";\n"
)

# Generate git_hash.h
set(GIT_HASH_H_FILE "${CMAKE_CURRENT_BINARY_DIR}/src/common/git_hash.h")
file(WRITE ${GIT_HASH_H_FILE}
    "#define GIT_BRANCH \"${GIT_BRANCH}\"\n"
    "#define GIT_HASH \"${GIT_HASH}\"\n"
    "#define GIT_HASH_SHORT \"${GIT_HASH_SHORT}\"\n"
    "#define GIT_TAG \"${GIT_TAG}\"\n"
)

# Include directories
include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}/src/common
    ${CMAKE_CURRENT_SOURCE_DIR}/src/blorb
    ${CMAKE_CURRENT_SOURCE_DIR}/src/dumb
    ${CMAKE_CURRENT_BINARY_DIR}/src/common
)

# Common library sources (excluding main.c which is in the executable)
set(COMMON_SOURCES
    src/common/buffer.c
    src/common/err.c
    src/common/fastmem.c
    src/common/files.c
    src/common/getopt.c
    src/common/hotkey.c
    src/common/input.c
    src/common/math.c
    src/common/object.c
    src/common/process.c
    src/common/quetzal.c
    src/common/random.c
    src/common/redirect.c
    src/common/screen.c
    src/common/sound.c
    src/common/stream.c
    src/common/table.c
    src/common/text.c
    src/common/variable.c
    ${VERSION_C_FILE}
)

# Blorb library sources
set(BLORB_SOURCES
    src/blorb/blorblib.c
)

# Dumb interface sources (for Android - no curses/SDL dependencies)
set(DUMB_SOURCES
    src/dumb/dumb_blorb.c
    src/dumb/dumb_init.c
    src/dumb/dumb_input.c
    src/dumb/dumb_output.c
    src/dumb/dumb_pic.c
)

# Create common library
add_library(frotz_common STATIC ${COMMON_SOURCES})
target_include_directories(frotz_common PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/src/common
    ${CMAKE_CURRENT_BINARY_DIR}/src/common
)

# Create blorb library
add_library(blorblib STATIC ${BLORB_SOURCES})
target_include_directories(blorblib PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/src/blorb
)

# Create dumb interface library
add_library(frotz_dumb STATIC ${DUMB_SOURCES})
target_include_directories(frotz_dumb PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/src/dumb
    ${CMAKE_CURRENT_SOURCE_DIR}/src/common
    ${CMAKE_CURRENT_SOURCE_DIR}/src/blorb
    ${CMAKE_CURRENT_BINARY_DIR}/src/common
)

# Main executable or shared library
if(ANDROID)
    # For Android, build as a shared library for JNI
    add_library(frotz SHARED
        src/common/main.c
    )
    target_link_libraries(frotz
        frotz_common
        frotz_dumb
        blorblib
        log
    )
    
    # Set library name
    set_target_properties(frotz PROPERTIES
        LIBRARY_OUTPUT_NAME "frotz"
    )
    
    # Android-specific: Set minimum API level if not already set
    if(NOT DEFINED ANDROID_PLATFORM_LEVEL)
        set(ANDROID_PLATFORM_LEVEL 21)  # Android 5.0 (Lollipop)
    endif()
else()
    # For non-Android, build as executable (dfrotz - dumb frotz)
    add_executable(dfrotz
        src/common/main.c
    )
    target_link_libraries(dfrotz
        frotz_common
        frotz_dumb
        blorblib
    )
endif()
