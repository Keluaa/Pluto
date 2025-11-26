
add_subdirectory(vendor/Soup)

file(GLOB PLUTO_SOURCES CONFIGURE_DEPENDS "*.?pp")
file(GLOB PLUTO_HEADERS CONFIGURE_DEPENDS "*.h")
add_library(pluto STATIC ${PLUTO_HEADERS} ${PLUTO_SOURCES})
target_link_libraries(pluto PRIVATE m soup)
target_include_directories(pluto PRIVATE "vendor/Soup/soup")
separate_arguments(_PLUTO_OPTIONS UNIX_COMMAND "${PLUTO_OPTIONS}")
target_compile_definitions(pluto PRIVATE ${PLUTO_OPTIONS})
