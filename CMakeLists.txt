cmake_minimum_required(VERSION 3.16)

project(
    cpp_playground
    VERSION 0.1.0
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(ZLIB REQUIRED)

add_subdirectory(src/my_math)

add_executable(cpp_playground src/cpp_playground.cpp)

target_link_libraries(cpp_playground PRIVATE my_math)
