# ImageLite - CMake

ImageLite-CMake 是一个用于学习 CMake 构建系统的 C++ 示例项目。

项目业务本身是轻量图像处理（裁剪、缩放、旋转、滤镜），重点在于通过真实代码练习 CMake 的核心能力：

- 多模块工程组织（core / filters / app / tests）
- 目标级配置（target_* 系列命令）
- 第三方依赖管理（FetchContent）
- 自动化代码生成（Python + add_custom_command）
- 自定义构建任务（add_custom_target）
- 单元测试集成（GoogleTest + CTest）
- 生成器表达式（按平台/编译器/构建类型差异化配置）

## 1. 项目结构

```text
ImageLite/
├── CMakeLists.txt                 # 顶层构建逻辑
├── apps/
│   └── cli/src/main.cpp           # 命令行入口
├── libs/
│   ├── core/                      # 核心模块
│   └── filters/                   # 过滤模块
├── tests/                         # 单元测试模块
│   ├── core_tests/
│   └── filters_tests/
├── scripts/
│   └── generate_formats.py        # 脚本自动化
└── sample_images/
	└── input.jpg                  # 示例输入图片
```

## 2. 你能学到的 CMake 知识点

### 2.1 目标导向（Target-based）配置

项目通过 `add_ImageLite_module_func(...)` 封装模块创建，并用 `target_compile_options`、`target_compile_definitions`、`target_include_directories` 精细控制每个目标，避免全局污染。

### 2.2 生成器表达式（Generator Expressions）

大量使用 `$<...>` 表达式实现“按条件生效”：

- 按编译器：GCC / Clang / MSVC
- 按构建类型：Debug / Release
- 按平台：Windows / Linux / macOS

### 2.3 第三方依赖管理

- `stb` 使用 `FetchContent` 拉取源码，再手动包装为 `INTERFACE` 库 `stb_image`
- `googletest` 使用 `FetchContent` 拉取并直接使用其提供的 `gtest` / `gtest_main` 目标

这两种方式正好体现“是否自带可用 CMake Target”的差异。

### 2.4 自动生成头文件

通过 `add_custom_command(OUTPUT ...)` 调用 Python 脚本：

- 输入：`scripts/generate_formats.py`
- 输出：`build/include/imagelite/formats.h`

并通过 `add_custom_target(GenerateFormats ALL ...)` + `add_dependencies(ImageLite GenerateFormats)` 保证编译前自动生成。

### 2.5 自定义构建任务

顶层 CMake 演示了三种常见模式：

- `add_custom_command(OUTPUT ...)`：生成 `build_info.txt`
- `add_custom_command(TARGET ... PRE_BUILD/POST_BUILD)`：构建前后复制/清理文件
- `add_custom_target(run ...)`：定义一键运行任务

### 2.6 测试体系

- 测试框架：GoogleTest
- 测试驱动：CTest
- 测试目标：`core_tests`、`filters_tests`
- 支持标签与过滤运行（`ctest -L` / `ctest -R`）

## 3. 环境要求

- CMake >= 3.10
- C++17 编译器（GCC / Clang / MSVC）
- Python 3（用于生成 `formats.h`）
- 网络连接（首次配置时 `FetchContent` 需要下载依赖）

## 4. 快速开始

### 4.1 配置工程

```bash
cmake -B build -DIMAGELITE_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
```

### 4.2 构建

```bash
cmake --build build -j
```

### 4.3 运行主程序

可执行文件通常在以下位置之一：

- `build/bin/ImageLite`
- `build/bin/debug/ImageLite`
- `build/bin/release/ImageLite`

示例命令：

```bash
./build/bin/ImageLite grayscale sample_images/input.jpg sample_images/output.png
./build/bin/ImageLite brightness sample_images/input.jpg sample_images/output_bright.jpg 1.3
./build/bin/ImageLite blur sample_images/input.jpg sample_images/output_blur.jpg 5
./build/bin/ImageLite resize sample_images/input.jpg sample_images/output_resize.jpg 512 512
./build/bin/ImageLite rotate sample_images/input.jpg sample_images/output_rotate.jpg
./build/bin/ImageLite crop sample_images/input.jpg sample_images/output_crop.jpg 50 50 400 300
```

如果你的生成器把程序输出到 `debug/release` 子目录，请把路径替换为对应目录。

### 4.4 运行测试

```bash
ctest --test-dir build
ctest --test-dir build -V
ctest --test-dir build -R Core
ctest --test-dir build -L fast
```

## 5. 与学习路径对应的阅读顺序

建议按下面顺序阅读源码，更容易把 CMake 和代码关联起来：

1. 顶层 `CMakeLists.txt`：理解总体构建流程与高级特性。
2. `libs/core/CMakeLists.txt`：理解模块化、依赖引入、平台宏、可见性设置。
3. `libs/filters/CMakeLists.txt`：理解模块间链接关系。
4. `tests/CMakeLists.txt`：理解测试目标创建与 CTest 注册。
5. `apps/cli/src/main.cpp`：理解最终可执行程序如何调用库。

## 6. 常用构建命令备忘

```bash
# 重新配置
cmake -B build

# 增量构建
cmake --build build

# 构建并运行自定义 run 目标
cmake --build build --target run

# 仅运行测试
ctest --test-dir build --output-on-failure
```

## 7. 这个项目适合谁？

如果你正在从“会写C/C++”过渡到“会组织工程构建”，这个项目可以帮助你把以下概念落地：

- 从单文件编译到多模块构建
- 从手工管理依赖到自动拉取依赖
- 从手动脚本到构建系统自动化
- 从“能跑”到“可测试、可扩展、可维护”

欢迎把它作为自己的 CMake 学习模板继续扩展，例如新增模块、引入安装导出、加入打包流程等~
