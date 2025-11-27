
add_subdirectory(vendor/Soup/soup)

set(PLUTO_LIB_SOURCES
    lapi.cpp
    lassertlib.cpp
    lauxlib.cpp
    lbase32.cpp
    lbase64.cpp
    lbaselib.cpp
    lbigint.cpp
    lbufferlib.cpp
    lcanvas.cpp
    lcatlib.cpp
    lcode.cpp
    lcorolib.cpp
    lcryptolib.cpp
    lctype.cpp
    ldblib.cpp
    ldebug.cpp
    ldo.cpp
    ldump.cpp
    lffi.cpp
    lfunc.cpp
    lgc.cpp
    lhttplib.cpp
    linit.cpp
    liolib.cpp
    ljson.cpp
    llex.cpp
    lmathlib.cpp
    lmem.cpp
    loadlib.cpp
    lobject.cpp
    lopcodes.cpp
    loslib.cpp
    lparser.cpp
    lregex.cpp
    lschedulerlib.cpp
    lsocketlib.cpp
    lstarlib.cpp
    lstate.cpp
    lstring.cpp
    lstrlib.cpp
    ltable.cpp
    ltablib.cpp
    ltm.cpp
    lundump.cpp
    lurllib.cpp
    lutf8lib.cpp
    lvector3lib.cpp
    lvm.cpp
    lxml.cpp
    lzio.cpp
)

set(PLUTO_LIB_HEADERS
    lapi.h
    lauxlib.h
    lcode.h
    lcryptolib.hpp
    lctype.h
    ldebug.h
    ldo.h
    lerrormessage.hpp
    lfunc.h
    lgc.h
    ljson.hpp
    ljumptabgcc.h
    ljumptab.h
    llex.h
    llimits.h
    lmem.h
    lobject.h
    lopcodes.h
    lopnames.h
    lparser.h
    lprefix.h
    lstate.h
    lstring.h
    lsuggestions.hpp
    ltable.h
    ltm.h
    luaconf.h
    lua.h
    lua.hpp
    lualib.h
    lundump.h
    lvm.h
    lzio.h
)

add_library(pluto_lib STATIC ${PLUTO_LIB_HEADERS} ${PLUTO_LIB_SOURCES})
target_link_libraries(pluto_lib PRIVATE m soup)
target_include_directories(pluto_lib PRIVATE "vendor/Soup/soup")
target_compile_definitions(pluto_lib PRIVATE ${_PLUTO_OPTIONS})
set_target_properties(pluto_lib PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION ON  # -flto
    POSITION_INDEPENDENT_CODE ON     # -fPIC
    CXX_VISIBILITY_PRESET hidden     # -fvisibility=hidden
)

add_library(pluto_lib.so SHARED ${PLUTO_LIB_HEADERS} ${PLUTO_LIB_SOURCES})
target_link_libraries(pluto_lib.so PRIVATE m soup)
target_include_directories(pluto_lib.so PRIVATE "vendor/Soup/soup")
target_compile_definitions(pluto_lib.so PRIVATE ${_PLUTO_OPTIONS})
set_target_properties(pluto_lib.so PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION ON  # -flto
    POSITION_INDEPENDENT_CODE ON     # -fPIC
    CXX_VISIBILITY_PRESET hidden     # -fvisibility=hidden
)

add_executable(pluto lua.cpp)
target_link_libraries(pluto PRIVATE pluto_lib)
target_compile_definitions(pluto PRIVATE ${_PLUTO_OPTIONS})
set_target_properties(pluto_lib PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION ON  # -flto
    POSITION_INDEPENDENT_CODE ON     # -fPIC
    CXX_VISIBILITY_PRESET hidden     # -fvisibility=hidden
)

if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang" OR CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    target_link_options(pluto PRIVATE "-export-dynamic")
endif()

add_executable(plutoc luac.cpp)
target_link_libraries(pluto PRIVATE pluto_lib)
target_compile_definitions(pluto PRIVATE ${_PLUTO_OPTIONS})
set_target_properties(pluto_lib PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION ON  # -flto
    POSITION_INDEPENDENT_CODE ON     # -fPIC
    CXX_VISIBILITY_PRESET hidden     # -fvisibility=hidden
)
