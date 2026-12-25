add_library(KeyGenDll_GenerateKeyExOpt SHARED)

if(MSVC)
    # MultiThreadedDebug (/MTd)
    # MultiThreaded (/MT)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

set_target_properties(KeyGenDll_GenerateKeyExOpt PROPERTIES 
    PREFIX ""
    IMPORT_PREFIX ""
)

target_sources(KeyGenDll_GenerateKeyExOpt PRIVATE
    GenerateKeyExOpt.cpp
)

target_include_directories(KeyGenDll_GenerateKeyExOpt PRIVATE
    .
)

target_compile_definitions(KeyGenDll_GenerateKeyExOpt PRIVATE
    GENERATEKEYEXOPTIMPL_EXPORTS
)
