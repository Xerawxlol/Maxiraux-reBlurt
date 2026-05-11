# CMakeList.txt : CMake project for Reblurt 1.0, include source and define
# project specific logic here.
#
cmake_minimum_required (VERSION 3.12)

# Enable Hot Reload for MSVC compilers if supported.
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

project ("Reblurt" VERSION 1.0)


# Add source to this project's executable.
add_executable(CMakeTarget
    "Reblurt 1.0.cpp"
    "Reblurt 1.0.h"

    "Libraries/Imgui/imgui.cpp"
    "Libraries/Imgui/imgui_draw.cpp"
    "Libraries/Imgui/imgui_tables.cpp"
    "Libraries/Imgui/imgui_widgets.cpp"
    "Libraries/Imgui/imgui_demo.cpp"

   "Libraries/Imgui/Backends/imgui_impl_win32.cpp"
    "Libraries/Imgui/Backends/imgui_impl_dx11.cpp"
)
target_include_directories(CMakeTarget PRIVATE
 "Libraries/Imgui"
 "Libraries/Imgui/Backends"
)
target_link_libraries(CMakeTarget PRIVATE
    d3d11.lib
    dxgi.lib
    d3dcompiler.lib
)


  set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT CMakeTarget)


# TODO: Add tests and install targets if needed.
