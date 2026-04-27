# # 创建库：STATIC(静态库）或 SHARED(动态库）
# add_library(ImageLite_filters STATIC
# src/filters.cpp)

# # 为库设置头文件路径：
# # PUBLIC：表示头文件对使用该库的目标可见。
# # PRIVATE：表示头文件仅对库本身可见。
# # INTERFACE：表示头文件仅对使用该库的目标可见，但不对库本身可见。
# target_include_directories(ImageLite_filters
# PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include
# )

add_ImageLite_module_func(ImageLite_filters STATIC
    src/filters.cpp
)

# 链接库，filters库依赖core库
target_link_libraries(ImageLite_filters
    PRIVATE ImageLite_core
)
