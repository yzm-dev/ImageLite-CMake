cmake_minimum_required(VERSION 3.10)

# 项目名称、版本和描述
project(ImageLite
   VERSION 1.0.2
   DESCRIPTION "Simple image processing library and tool built with C++ and CMake"
)

# 设置开启测试
# 可在 cmake -B build -DIMAGELITE_BUILD_TESTS=ON/OFF 来启用或禁用测试构建
option(IMAGELITE_BUILD_TESTS "Build the test suite" ON)

# 激活 CTest 支持
if(IMAGELITE_BUILD_TESTS)
   enable_testing()
   add_subdirectory(tests)
endif()

# 设置 C++ 版本一致，且不使用编译器特定的扩展
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 设置CMake编译最终程序的输出目录
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# 设置图片存放目录
set(SAMPLE_IMAGES_DIR ${PROJECT_SOURCE_DIR}/sample_images)

# 定义函数封装子模块代码
function(add_ImageLite_module_func name lib_type)
   # 创建库
   add_library(${name} ${lib_type}
      ${ARGN}
   )

   # 链接头文件和依赖头文件
   target_include_directories(${name}
      PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include
   )

   # ===================================================
   # [高级用法：生成器表达式]
   # 相比全局指令 (如 set_directory_properties, add_compile_options) 更好，因为它的作用域被严格限制在当前的 target (${name})，不会污染其他目标。

   # 1. 设置编译器特定的基础警告级别
   # 语法说明：$<TARGET:RESULT>，如果 TARGET 的条件为真，则应用 RESULT
   target_compile_options(${name} PRIVATE
      $<$<CXX_COMPILER_ID:GNU>:-Wall -Wextra> # 如果编译器是 GCC，则添加 -Wall -Wextra
      $<$<CXX_COMPILER_ID:Clang>:-Wall -Wextra> # 如果编译器是 Clang，则添加 -Wall -Wextra
      $<$<CXX_COMPILER_ID:MSVC>:/W4> # 如果编译器是 MSVC，则添加 /W4 (警告级别4)
   )

   # 2. 设置不同操作系统的预编译宏定义 (Macros)
   target_compile_definitions(${name} PRIVATE
      $<$<PLATFORM_ID:Windows>:IMAGELITE_WINDOWS> # Windows 平台下定义宏 IMAGELITE_WINDOWS
      $<$<PLATFORM_ID:Linux>:IMAGELITE_LINUX> # Linux 平台下定义宏 IMAGELITE_LINUX
      $<$<PLATFORM_ID:Darwin>:IMAGELITE_MACOS> # macOS 平台下定义宏 IMAGELITE_MACOS
   )

   # 3. 设置 Debug (调试) 模式专属的编译选项
   # 语法说明：$<AND:条件1,条件2> 只有当两个条件都满足时，再应用后面的选项
   target_compile_options(${name} PRIVATE
      $<$<AND:$<CONFIG:Debug>,$<CXX_COMPILER_ID:GNU>>:-Wpedantic -g> # GCC且为Debug模式：开启严格语法检查并生成调试信息(-g)
      $<$<AND:$<CONFIG:Debug>,$<CXX_COMPILER_ID:Clang>>:-Wpedantic -g> # Clang且为Debug模式：开启严格语法检查并生成调试信息(-g)
      $<$<AND:$<CONFIG:Debug>,$<CXX_COMPILER_ID:MSVC>>:/Zi /Od> # MSVC且为Debug模式：生成完整调试信息(/Zi)并禁用优化(/Od)·
   )

   # 4. 设置 Release (发布) 模式专属的编译优化选项
   # 语法说明：$<OR:条件1,条件2> 满足任意一个条件即可
   target_compile_options(${name} PRIVATE

      # (GCC 或 Clang) 且为Release模式：开启 -O3 最大优化
      $<$<AND:$<CONFIG:Release>,$<OR:$<CXX_COMPILER_ID:GNU>,$<CXX_COMPILER_ID:Clang>>>:-O3>

      # MSVC且为Release模式：开启 /O2 速度优化
      $<$<AND:$<CONFIG:Release>,$<CXX_COMPILER_ID:MSVC>>:/O2>
   )

   # ===================================================
endfunction()

# 添加子模块，每个子模块有单独的 CMakeLists.txt
add_subdirectory(libs/core)
add_subdirectory(libs/filters)

# 添加可执行文件
add_executable(ImageLite apps/cli/src/main.cpp)

# 设置可执行文件输出目录，区分 Debug 和 Release 模式
set_target_properties(ImageLite PROPERTIES
   RUNTIME_OUTPUT_DIRECTORY_DEBUG "${CMAKE_BINARY_DIR}/bin/debug"
   RUNTIME_OUTPUT_DIRECTORY_RELEASE "${CMAKE_BINARY_DIR}/bin/release"
)

# 包括用脚本生成的 formats.h 头文件
target_include_directories(ImageLite PRIVATE
   ${CMAKE_BINARY_DIR}/include
   ${PROJECT_SOURCE_DIR}/libs/core/include
)

# 链接 core 和 filter 库
target_link_libraries(ImageLite
   PRIVATE ImageLite_core
   PRIVATE ImageLite_filters
)

# find_library: 用于在系统中查找未由 CMake 直接管理的库
# find_library(
# <variable>          # 必填：用于存储结果的变量名
# <library_name>      # 必填：要查找的库名称
# [PATHS paths..]     # 可选：指定搜索的特定路径
# [NO_DEFAULT_PATH]   # 可选：不使用系统默认搜索路径
# [REQUIRED]          # 可选：如果未找到则报错停止构建
# )

# find_package: 用于在系统中查找由 CMake 直接支持或配置的包（一组库）
# find_package(
# <PackageName>           # 必填：要查找的包名称 -> CMake 执行该命令后会设置相关的变量 (例: 包名为 PNG => 找到会带有定义变量 PNG_FOUND, PNG_INCLUDE_DIRS, PNG_LIBRARIES, PNG_VERSION)
# [version]               # 可选：要求的版本号
# [NO_DEFAULT_PATH]       # 可选：不使用系统默认搜索路径
# [REQUIRED]              # 可选：如果未找到则报错停止构建
# [COMPONENTS comp1...]   # 可选：指定要查找的具体组件
# )

# ----------------------------------------------------
# 自动化构建 (BUILD AUTOMATION)
# 使用 Python 脚本来生成一个头文件 (脚本位于 scripts/generate_formats.py)
# 查找 Python 解释器
find_package(Python REQUIRED COMPONENTS Interpreter)
message(STATUS "Python 解释器路径: ${Python_EXECUTABLE}")

# 为生成文件创建输出目录
file(MAKE_DIRECTORY ${CMAKE_BINARY_DIR}/include/imagelite)

# 生成 formats.h
add_custom_command(
   OUTPUT ${CMAKE_BINARY_DIR}/include/imagelite/formats.h
   COMMAND ${Python_EXECUTABLE} ${CMAKE_SOURCE_DIR}/scripts/generate_formats.py
   WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
   COMMENT "Generating supported image formats header..."
   VERBATIM
)

# 用target触发 formats.h 生成命令
add_custom_target(GenerateFormats ALL
   DEPENDS ${CMAKE_BINARY_DIR}/include/imagelite/formats.h
)

# 确保 ImageLite 在编译前，formats.h 已经被生成
add_dependencies(ImageLite GenerateFormats)

# ----------------------------------------------------

# 模式一：生成文件OUTPUT模式
add_custom_command(
   OUTPUT "${CMAKE_BINARY_DIR}/build_info.txt" # 在 build 目录下生成 build_info.txt 文件
   COMMAND ${CMAKE_COMMAND} -E echo "ImageLite Build Information" >> "${CMAKE_BINARY_DIR}/build_info.txt" # 写入信息到 build 的 build_info.txt

   # COMMAND ${CMAKE_COMMAND} -E 后面能用简单文件命令（跨平台）
   # 如：copy copy_directory, make_directory, echo, remove, touch 等
   COMMAND ${CMAKE_COMMAND} -E echo "CMake Version: ${CMAKE_VERSION}" >> "${CMAKE_BINARY_DIR}/build_info.txt"
   COMMAND ${CMAKE_COMMAND} -E echo "C++ Compiler: ${CMAKE_CXX_COMPILER_VERSION}" >> "${CMAKE_BINARY_DIR}/build_info.txt"
   COMMAND ${CMAKE_COMMAND} -E echo "System: ${CMAKE_SYSTEM_NAME} ${CMAKE_SYSTEM_VERSION}" >> "${CMAKE_BINARY_DIR}/build_info.txt"
   COMMAND ${CMAKE_COMMAND} -E echo "Project Version: ${PROJECT_VERSION}" >> "${CMAKE_BINARY_DIR}/build_info.txt"
   COMMAND ${CMAKE_COMMAND} -E echo "Project Description: ${PROJECT_DESCRIPTION}" >> "${CMAKE_BINARY_DIR}/build_info.txt"

   COMMENT "成功创建详细的构建信息文件 --> build_info.txt..."
   VERBATIM # 确保命令中的特殊字符被正确处理（跨平台）
)

add_custom_target(Test_add_custom_command
   ALL # 加上 ALL , 任务会包含在每次”默认构建中“。
   DEPENDS ${CMAKE_BINARY_DIR}/build_info.txt # 触发 add_custom_command(OUTPUT) 生成 build_info.txt
)

# 模式二：绑定目标TARGET模式
add_custom_command(
   TARGET ImageLite # 绑定到 ImageLite 目标
   PRE_BUILD # 在 ImageLite 构建前执行，可选： PRE_LINK 和 POST_BUILD
   COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_SOURCE_DIR}/README.md" "${CMAKE_BINARY_DIR}/bin/README.md"
   COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/temp"
   COMMENT "ImageLite编译前工作：复制 README.md 到 build/bin 目录，并创建 temp 目录..."
)

add_custom_command(
   TARGET ImageLite
   POST_BUILD # 在 ImageLite 构建后执行
   COMMAND ${CMAKE_COMMAND} -E rm -rf "${CMAKE_BINARY_DIR}/temp"
   COMMENT "ImageLite编译后工作：删除 build 下的 temp 目录..."
)

# 模式三：直接命令模式
# 示例：cmake --build build --target run
add_custom_target(run # ALL # 加上 ALL , 任务会包含在每次”默认构建中“。
   COMMAND ImageLite blur ${SAMPLE_IMAGES_DIR}/input.jpg ${SAMPLE_IMAGES_DIR}/output.jpg 5
   DEPENDS ImageLite # 确保在运行之前构建 ImageLite 可执行文件
   WORKING_DIRECTORY ${CMAKE_RUNTIME_OUTPUT_DIRECTORY} # 命令执行的工作目录
   COMMENT "开始运行 ImageLite blur input.jpg output.jpg 5 命令..."
)

# ===================================================
# [高级用法：生成器表达式]
# CLI（命令行程序）专属的编译选项 - 仅限制并影响 ImageLite 这个可执行文件
target_compile_options(ImageLite PRIVATE

   # 为我们的应用程序代码启用额外的严格警告检查
   $<$<CXX_COMPILER_ID:GNU>:-Wall -Wextra -Wpedantic -Wconversion -Wshadow> # GCC：开启各类安全预警检查 (如类型隐式转换、变量覆盖等)
   $<$<CXX_COMPILER_ID:Clang>:-Wall -Wextra -Wpedantic -Wconversion -Wshadow> # Clang：同GCC
   $<$<CXX_COMPILER_ID:MSVC>:/W4 /WX> # MSVC：开启/W4高级别警告，并且将所有警告视为错误(/WX)
)

# 添加 Debug (调试) 模式专属的编译选项
target_compile_options(ImageLite PRIVATE

   # GCC 或 Clang，且为 Debug 模式：生成调试信息 (-g) 并彻底关闭编译器优化 (-O0)，方便单步调试
   $<$<AND:$<CONFIG:Debug>,$<OR:$<CXX_COMPILER_ID:GNU>,$<CXX_COMPILER_ID:Clang>>>:-g -O0>

   # MSVC 且为 Debug 模式：生成完整调试信息 (/Zi)，关闭优化 (/Od)，并开启基本运行时检查发现越界等异常 (/RTC1)
   $<$<AND:$<CONFIG:Debug>,$<CXX_COMPILER_ID:MSVC>>:/Zi /Od /RTC1>
)

# 添加 Release (发布) 模式专属的编译优化选项
target_compile_options(ImageLite PRIVATE

   # GCC 或 Clang，且为 Release 模式：开启 -O3 最高级别性能优化
   $<$<AND:$<CONFIG:Release>,$<OR:$<CXX_COMPILER_ID:GNU>,$<CXX_COMPILER_ID:Clang>>>:-O3>

   # MSVC 且为 Release 模式：开启 /O2 速度优化，使生成的程序运行更快
   $<$<AND:$<CONFIG:Release>,$<CXX_COMPILER_ID:MSVC>>:/O2>
)

# ===================================================

# <--编译自动化-->
# cmake -B build 默认构建类型为空
# 下方设置如果没有指定构建类型，则使用 Release 模式
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
   set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Choose build type: Debug Release RelWithDebInfo MinSizeRel" FORCE)
endif()

# 打印当前的变异类型
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")