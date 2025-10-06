cmake_minimum_required(VERSION 3.25)
project(RollDiceServer)
# Set C++ standard (e.g., C++17)
set(CMAKE_CXX_STANDARD 17)
set(project_name roll-dice-server)

# Define your project's source files
set(SOURCES
    main.cpp  # Add your source files here
)

# Create an executable target
add_executable(dice-server ${SOURCES})

# Detect root if not provided
if (NOT OATPP_ROOT)
  set(OATPP_ROOT ../oatpp)
endif()



if (WIN32)
    set(OATPP_LIB_NAMES oatpp oatpp.lib)
else()
    set(OATPP_LIB_NAMES oatpp liboatpp.a)
endif()

# Diretórios de include
include_directories(${OATPP_ROOT}/src)

# Locais possíveis de libs (build e instalação)
set(OATPP_LIB_HINTS
    "${OATPP_ROOT}/build/src"
    "${OATPP_ROOT}/build/src/Debug"
    "${OATPP_ROOT}/build/src/Release"
    "${OATPP_ROOT}/lib"
)

# Tenta localizar a biblioteca
find_library(OATPP_LIB
    NAMES ${OATPP_LIB_NAMES}
    HINTS ${OATPP_LIB_HINTS}
    NO_DEFAULT_PATH
)

# Debug info
message(STATUS "OATPP_ROOT = ${OATPP_ROOT}")
message(STATUS "OATPP_LIB  = ${OATPP_LIB}")


if (NOT OATPP_LIB)
  message(FATAL_ERROR "Did not find oatpp library under ${OATPP_ROOT}")
endif()

#set the path to the directory containing "oatpp" package configuration files
include_directories(${OATPP_ROOT}/src)

if (WIN32)
  target_link_libraries(dice-server PRIVATE ${OATPP_LIB} ws2_32)
else()
  target_link_libraries(dice-server PRIVATE ${OATPP_LIB})
endif()

if (MSVC)
    target_compile_options(dice-server PRIVATE /W4)
else()
    target_compile_options(dice-server PRIVATE -Wall -Wextra -Wpedantic)
endif()

