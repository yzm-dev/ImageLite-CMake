# 用于自动从存储库中提取内容
include(FetchContent)

# 依赖集成会自动创建一下变量：
# - "stb_SOURCE_DIR" for code download
# - "stb_BINARY_DIR" for build output
# - "stb_POPULATED" bool flag for population status
FetchContent_Declare(
    stb # local identifier
    GIT_REPOSITORY https://github.com/nothings/stb.git # repo
    GIT_TAG master # version
)
FetchContent_MakeAvailable(stb) # 下载并添加到构建中

# stb 没有自带 CMake 构建系统, 手动创建 stb_image 库并在下面链接给 ImageLite_core
add_library(stb_image INTERFACE)
target_include_directories(stb_image SYSTEM INTERFACE ${stb_SOURCE_DIR})

# 创建库：STATIC(静态库）或 SHARED(动态库）
# add_library(ImageLite_core STATIC
# src/core.cpp
# src/image.cpp
# src/platform_info.cpp
# )

# 为库设置头文件路径：
# PUBLIC：表示头文件对使用该库的目标可见。
# PRIVATE：表示头文件仅对库本身可见。
# INTERFACE：表示头文件仅对使用该库的目标可见，但不对库本身可见。
# target_include_directories(ImageLite_core
# PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include
# PRIVATE ${PROJECT_SOURCE_DIR}/external/stb
# )

# 使用函数封装创建库，简化代码
add_ImageLite_module_func(ImageLite_core STATIC
    src/core.cpp
    src/image.cpp
    src/platform_info.cpp
)

# 必须将 stb_image 链接给 ImageLite_core，不然FetchContent抓取的 stb 库不会被正确链接。
target_link_libraries(ImageLite_core PRIVATE stb_image)

# 开启位置无关代码、隐藏内部实现符号
set_target_properties(ImageLite_core PROPERTIES
    POSITION_INDEPENDENT_CODE ON # 相当于 GCC/Clang 中的 -fPIC 。作用：告诉编译器生成的机器码不使用绝对内存地址，而是使用相对地址。
    CXX_VISIBILITY_PRESET hidden # 相当于 GCC/Clang 中的 -fvisibility=hidden。作用：默认将库里面的所有函数、类（统称“符号”）都“藏”起来，不暴露给外部。
)

# 获取并打印 ImageLite_core 的符号可见性设置，验证是否正确应用了 CXX_VISIBILITY_PRESET
get_target_property(VISIBILITY ImageLite_core CXX_VISIBILITY_PRESET)
message("Visibility for ImageLite_core: ${VISIBILITY}")

# 根据构建类型（Debug 或 Release）动态设置 C++ 预编译宏：
# - Debug 模式：定义 IMAGELITE_DEBUG 和 IMAGELITE_ENABLE_LOGGING（用于开启调试代码和日志）
# - Release 模式：定义 IMAGELITE_RELEASE（用于禁用调试特性，提升性能）
target_compile_definitions(ImageLite_core PRIVATE
    $<$<CONFIG:Debug>:IMAGELITE_DEBUG>
    $<$<CONFIG:Debug>:IMAGELITE_ENABLE_LOGGING>
    $<$<CONFIG:Release>:IMAGELITE_RELEASE>
)

# 设置平台检测的宏定义
if(WIN32)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_WINDOWS=1)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_NAME="Windows")
elseif(APPLE)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_MACOS=1)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_NAME="macOS")
elseif(UNIX)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_LINUX=1)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_NAME="Linux")
else()
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_UNKNOWN=1)
    target_compile_definitions(ImageLite_core PUBLIC IL_PLATFORM_NAME="Unknown")
endif()
