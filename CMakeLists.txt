cmake_minimum_required(VERSION 3.20)

project(pluto C CXX)

option(PLUTO_OPTIONS "Pluto configuration options and feature flags" "")

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(src)
