# CMake cheatsheet

## message

`message([STATUS] "CMAKE_BINARY_DIR: " ${CMAKE_BINARY_DIR})`

## define output directory

`SET(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR}/bin)`


## target_link_libraries的属性

https://cmake.org/cmake/help/v3.0/command/target_link_libraries.html

https://blog.csdn.net/turbock/article/details/90034787

当创建动态库时，

    如果源文件(例如CPP)中包含第三方头文件，但是头文件（例如hpp）中不包含该第三方文件头，采用PRIVATE。
    如果源文件和头文件中都包含该第三方文件头，采用PUBLIC。
    如果头文件中包含该第三方文件头，但是源文件(例如CPP)中不包含，采用 INTERFACE。


## 命令表

| 命令 | 含义 | 例子 | 文档 | 额外注释 |
|--------|--------|--------|--------|--------|
| **add_executable** | 编译连接某些cpp<br/>成为可执行文件 | add_executable(Hello <br/>src/main.cpp src/foo.cpp)<br/>来自[例子1](https://github.com/mortennobel/CMake-Cheatsheet/blob/master/examples/example1/CMakeLists.txt) | [add_executable( &lt;name&gt; [WIN32] <br/>[MACOSX_BUNDLE]<br/>[EXCLUDE_FROM_ALL]<br/>[source1] [source2 ...])](https://cmake.org/cmake/help/latest/command/add_executable.html) | 如果使用target_sources()<br />则cpp文件可省略 |
| set | 设置变量(正常、<br\>高速缓存、环境变量) | SET(APP_NAME test) | [set(&lt;variable> &lt;value>... [PARENT_SCOPE])](https://cmake.org/cmake/help/latest/command/set.html?highlight=set) | PARENT_SCOPE是<br\>cmake的特殊机制 |
| TARGET_LINK_LIBRARIES | 明确编译目标的<br/>依赖库或gflags | target_link_libraries(Hello Foo)<br/>来自[例子6](https://github.com/mortennobel/CMake-Cheatsheet/blob/master/examples/example6/CMakeLists.txt)<br/>TARGET_LINK_LIBRARIES(${APP_NAME}<br/><br/> ${PROJECT_SOURCE_DIR}/Lib/libfswaplib.so <br/>  ${OPENGL_LIBRARIES}<br/>...<br/>) | [target_link_libraries(&lt;target> ... &lt;item>... ...)](https://cmake.org/cmake/help/latest/command/target_link_libraries.html?highlight=target_link_libraries) | item可以的类型：1.库target 2.库完整路径 3.库简化名称 4.连接符号 5. 表达式 |
| **add_library** | 添加库作为target | [ADD_LIBRARY(${LIBRARY_NAME} SHARED ${include} ${include_api} ${include_seeta} ${src} ${utils}) | add_library(&lt;name> [STATIC / SHARED / MODULE] <br/> [EXCLUDE_FROM_ALL] source1 [source2 ...])](https://cmake.org/cmake/help/v3.0/command/add_library.html?highlight=add_library) | 里面关于c系列动态库、<br/>静态库、module库描述<br/>相当简短准确 |
| ADD_DEFINITIONS | 编译过程添加define宏变量 | ADD_DEFINITIONS(-DPROJ_PATH="${CMAKE_SOURCE_DIR}/") | [add_definitions(-DFOO -DBAR ...)](https://cmake.org/cmake/help/latest/command/add_definitions.html?highlight=add_definitions) | 类似make中的-D |
| FIND_PACKAGE | 检查依赖软件（？用什么方法） | FIND_PACKAGE( Boost COMPONENTS filesystem system thread REQUIRED) | [find_package(&lt;PackageName> [version] [EXACT] [QUIET] [MODULE] <br/> [REQUIRED] [[COMPONENTS] [components...]] <br/> [OPTIONAL_COMPONENTS components...] <br\> [NO_POLICY_SCOPE])](https://cmake.org/cmake/help/latest/command/find_package.html?highlight=find_package) | ni |
| INCLUDE_DIRECTORIES | 添加包含文件路径 | INCLUDE_DIRECTORIES(<br/>/usr/local/include<br/>  ${OpenCV_INCLUDE_DIRS}<br/> ${PROJECT_SOURCE_DIR}/../caffe_deploy/include<br/>) | [link](https://cmake.org/cmake/help/latest/prop_tgt/INCLUDE_DIRECTORIES.html?highlight=include_directories) | 最终路径，插入等，还可以用target_include_directories()、set_property()等查看 |
| link_directories | 设置链接器等搜索路径 | link_directories(<br/>/usr/lib <br/> ${OpenCV_LIB_DIR} <br/>   ) | [link_directories(directory1 directory2 ...)](https://cmake.org/cmake/help/v3.0/command/link_directories.html?highlight=link_directories) | !大写的LINK_DIRECTORIES和link_directories并不相同，一个是只读，一个是设置 |
| AUX_SOURCE_DIRECTORY | 赋值出该目录下所有源文件 | AUX_SOURCE_DIRECTORY(./include include) <br/> AUX_SOURCE_DIRECTORY(./include/c_api include_api) | [aux_source_directory(&lt;dir> &lt;variable>)](https://cmake.org/cmake/help/v3.0/command/aux_source_directory.html?highlight=aux_source_directory) | ni |
| target_link_libraries | 明确指出编译目标时链接的库与flags | TARGET_LINK_LIBRARIES(${LIBRARY_NAME} <br/> ${PROJECT_SOURCE_DIR}/../caffe_deploy/build/lib/libcaffe.so <br/> /usr/lib/x86_64-linux-gnu/libglut.so <br/> ) | [target_link_libraries(&lt;target> [item1 [item2 [...]]][[debug/optimized/general] &lt;item>] ...)](https://cmake.org/cmake/help/v3.0/command/target_link_libraries.html?highlight=target_link_libraries) | ni |
| add_subdirectory | 在build目录中<br/>建立子文件夹 | ADD_SUBDIRECTORY(main_tests) | [add_subdirectory](https://cmake.org/cmake/help/v3.0/command/add_subdirectory.html?highlight=add_subdirectory)(source_dir [binary_dir] <br\> [EXCLUDE_FROM_ALL]) | ni |
|cmake_policy | 恢复历史版本的cmake特性，以免除生成的bug
| include |  |  include(cmake/Dependencies.cmake) |



## 可能的宏定义

PROJECT_SOURCE_DIR

CMAKE_MODULE_PATH