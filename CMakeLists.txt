cmake_minimum_required(VERSION 3.20)

project(pluto C CXX)

option(PLUTO_OPTIONS "Pluto configuration options and feature flags" "")
separate_arguments(_PLUTO_OPTIONS UNIX_COMMAND "${PLUTO_OPTIONS}")

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(src)
