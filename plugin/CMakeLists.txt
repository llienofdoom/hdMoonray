# Copyright 2023-2024 DreamWorks Animation LLC
# SPDX-License-Identifier: Apache-2.0

install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/plugInfo.json
        DESTINATION plugin/pxr)

add_subdirectory(hd_moonray)
add_subdirectory(hd_moonray_debug)
add_subdirectory(houdini)
# hdMoonrayAdapters sources include usdImaging/light*Adapter.h which triggers a
# SdfChildrenProxy::_Set instantiation error in Houdini 20.5's USD 24.3 headers.
# Skip the adapters entirely for Houdini builds (they are standalone USD plugins
# with no link-time dependents, so omitting them does not break hd_moonray).
if (NOT MOONRAY_USE_HOUDINI)
    add_subdirectory(adapters)
endif()
