
file(GLOB SOUP_SOURCES CONFIGURE_DEPENDS "soup/*.?pp")
add_library(soup STATIC ${SOUP_SOURCES})
