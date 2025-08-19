cmake_minimum_required(VERSION 3.13 FATAL_ERROR)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

project(senlye VERSION 1.0.0 LANGUAGES CXX)

add_executable(senlye src/main.cpp)

find_package(Qt6 REQUIRED COMPONENTS Core)
target_link_libraries(senlye PRIVATE Qt6::Core)
