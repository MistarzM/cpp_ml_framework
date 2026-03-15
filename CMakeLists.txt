cmake_minimum_required(VERSION 3.16)
project(ml_framework LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)

file(GLOB SRC_FILES src/*.cpp)

add_executable(ml_framework ${SRC_FILES})

target_include_directories(ml_framework 
    PRIVATE
        ${PROJECT_SOURCE_DIR}/include
)
