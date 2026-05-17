# ===================================================
# 测试运行指南 (使用 CTest 命令行)
# ===================================================
# 运行所有测试:                     ctest --test-dir build
# 运行所有测试并输出详细日志:         ctest --test-dir build -V
# 运行指定名称的测试 (包含 Core):    ctest --test-dir build -R Core
# 运行指定标签的测试 (如 fast 标签):  ctest --test-dir build -L fast

# ===================================================
# 1. 引入测试依赖 (Google Test)
# ===================================================
# 最佳实践：使用 FetchContent 自动下载并在项目中静态编译 GTest。
# 这样不需要手动安装，还能彻底解决 macOS 下烦人的 dyld 动态库找不到的问题！
include(FetchContent)
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE
)

# 配置 GTest
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

# ===================================================
# 2. 定义测试目标：Core (核心模块) Tests
# ===================================================
add_executable(core_tests
    core_tests/test_image.cpp
    core_tests/test_core.cpp
)

# 链接核心库与 GTest
target_link_libraries(core_tests
    PRIVATE
    ImageLite_core
    gtest
    gtest_main
)

# ===================================================
# 3. 定义测试目标：Filters (滤镜模块) Tests
# ===================================================
add_executable(filters_tests
    filters_tests/test_filters.cpp
)

# 链接核心库、滤镜库与 GTest
target_link_libraries(filters_tests
    PRIVATE
    ImageLite_core
    ImageLite_filters
    gtest
    gtest_main
)

# ===================================================
# 4. 注册测试并设置属性
# ===================================================
# 向 CTest 注册这两个测试目标
add_test(NAME CoreTests COMMAND core_tests)
add_test(NAME FiltersTests COMMAND filters_tests)

# 设置测试超时时间
set_tests_properties(CoreTests PROPERTIES
    TIMEOUT 10 # 如果核心测试耗时超过 10 秒则视为失败
)

# 给测试分类打标签 (方便使用 ctest -L <label> 过滤执行)
set_tests_properties(CoreTests PROPERTIES
    LABELS "core;fast"
)

set_tests_properties(FiltersTests PROPERTIES
    LABELS "filters"
)