add_library(KeyGenDll_GenerateKeyEx SHARED)

if(MSVC)
    # MultiThreadedDebug (/MTd)
    # MultiThreaded (/MT)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

set_target_properties(KeyGenDll_GenerateKeyEx PROPERTIES 
    PREFIX ""
    IMPORT_PREFIX ""
)

target_sources(KeyGenDll_GenerateKeyEx PRIVATE
    GenerateKeyExImpl.cpp
)

target_include_directories(KeyGenDll_GenerateKeyEx PRIVATE
    .
)

target_compile_definitions(KeyGenDll_GenerateKeyEx PRIVATE
    KEYGENALGO_EXPORTS
)
