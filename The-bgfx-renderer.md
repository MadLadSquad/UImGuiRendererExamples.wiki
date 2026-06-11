The bgfx renderer uses the [bgfx library](https://github.com/bkaradzic) to do rendering operations in an API-agnostic manner.

## Testing the bgfx renderer
### Building
In your root project directory, clone [bgfx.cmake](https://github.com/bkaradzic/bgfx.cmake) with submodules:
```
user $ git clone https://github.com/bkaradzic/bgfx.cmake --recursive
```
Next, in your `Config/cmake/UImGuiDemo.cmake`, make sure your custom setup and compile steps look like this:
```cmake
function(custom_setup_step)
    add_subdirectory(bgfx.cmake/)

    if(EMSCRIPTEN)
        # bx.cmake adds -msse4.2 as PUBLIC, which propagates to bimg_encode via
        # its public bx link. That defines __SSE4_1__, causing ProcessRGB.cpp to
        # include <x86intrin.h>, which pulls in ia32intrin.h with non-WASM builtins
        # (RDPMC, WBINVD, EFLAGS, etc.) that have no WebAssembly equivalent.
        # Strip the flag from bx's propagated interface; bx itself retains it in
        # its own COMPILE_OPTIONS for internal SIMD math.
        get_target_property(_bx_iface_opts bx INTERFACE_COMPILE_OPTIONS)
        if(_bx_iface_opts)
            list(REMOVE_ITEM _bx_iface_opts "$<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-msse4.2>")
            set_target_properties(bx PROPERTIES INTERFACE_COMPILE_OPTIONS "${_bx_iface_opts}")
        endif()
        target_compile_options(bx PUBLIC -msimd128)
    endif()
endfunction()
 
function(custom_compile_step)
    if (EMSCRIPTEN)
        target_link_libraries(UImGuiDemo bgfx)
    elseif (WIN32)
         target_link_libraries(UntitledImGuiFramework bgfx)
         target_compile_options(UntitledImGuiFramework PRIVATE "/Zc:preprocessor")
    else ()
        target_link_libraries(UImGuiDemoLib bgfx)
    endif ()
    include_directories(bgfx.cmake/bgfx/include bgfx.cmake/bx/include bgfx.cmake/bimg/include)
endfunction()
```
In `bgfx.cmake/CMakeLists.txt`, make sure to explicitly disable `BGFX_CONFIG_MULTITHREADED`:
```cmake
option(BGFX_CONFIG_MULTITHREADED "Build bgfx with multithreaded configuration" OFF)
```

> [!CAUTION]
> Leaving `BGFX_CONFIG_MULTITHREADED` enabled will result in nothing being output to the screen, as the example backend code is not written to be used in a multithreaded configuration.

> [!TIP]
> For faster compile times, you can also disable `BGFX_BUILD_TOOLS`, `BGFX_BUILD_EXAMPLES` and `BGFX_INSTALL`.

### Integrating the renderer
In `Source/Instance.hpp`, include the bgfx renderer:
```cpp
#include <UImGuiRendererExamples/bgfx/bgfx.hpp>
```
And create an instance of the `UImGuiRendererExamples::BGFXRenderer` class as a member variable inside the `UImGuiDemo::Instance` class.

After that, in `Source/Instance.cpp`, make sure your constructor looks like this:
```cpp
UImGuiDemo::Instance::Instance() noexcept
{
    initInfo =
    {
        .titlebarComponents = { reinterpret_cast<UImGui::TitlebarComponent*>(&title) },
        .windowComponents = { reinterpret_cast<UImGui::WindowComponent*>(&demoWindow) },
        .customRenderer = &bgfxRenderer,
        UIMGUI_INIT_INFO_DEFAULT_DIRS,
    };
}
```

### Integrating the custom texture
A custom texture renderer is also provided. To use it, include the following in `Source/Instance.hpp`:
```cpp
#include <UImGuiRendererExamples/bgfx/bgfx.hpp>
#include <UImGuiRendererExamples/bgfx/bgfx_texture.hpp>
```
Create an instance of `UImGuiRendererExamples::BGFXTexture` as a member variable inside the `UImGuiDemo::Instance` class and then pass the instance to the init info:
```cpp
UImGuiDemo::Instance::Instance() noexcept
{
    initInfo =
    {
        .titlebarComponents = { reinterpret_cast<UImGui::TitlebarComponent*>(&title) },
        .windowComponents = { reinterpret_cast<UImGui::WindowComponent*>(&demoWindow) },
        .customRenderer = &bgfxRenderer,
        .customTexture = &bgfxTexture,
        UIMGUI_INIT_INFO_DEFAULT_DIRS,
    };
}
```

### Testing
The example bgfx renderer can run on any operating system that is supported by the framework. It can also be compiled with [Emscripten](https://emscripten.org) for targeting WASM.