cmake_minimum_required(VERSION 3.13 FATAL_ERROR)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

project(senlye)
add_executable(senlye src/main.cpp)

add_subdirectory(third_party/qt5)
target_link_libraries(senlye qt5)
