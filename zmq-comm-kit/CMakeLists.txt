cmake_minimum_required(VERSION 3.12) # Cmake版本要求
project(zmq_component VERSION 1.0.0 LANGUAGES CXX) #定义项目名称为 zmq_component，项目版本号为 1.0.0，并指定编程语言为 C++ (CXX)

find_package(PkgConfig REQUIRED) # 查找 PkgConfig工具
pkg_search_module(ZMQ REQUIRED libzmq) #使用 pkg-config来查找名为 libzmq的 ZeroMQ 库
find_package(Threads REQUIRED) # 查找线程库

include_directories(
    include
) # 包含头文件目录

add_library(zmq_component SHARED
    src/ZmqInterface.cpp
    src/ZmqServer.cpp
    src/ZmqClient.cpp
) #生成一个名为 zmq_component的动态链接库

target_link_libraries(zmq_component
     zmq
    Threads::Threads
) # 指定生成的 zmq_component共享库需要链接到哪些外部库，包括 ZeroMQ 库和线程库

install(DIRECTORY include/ DESTINATION include) # 安装头文件目录，默认为/usr/local/include
install(TARGETS zmq_component DESTINATION lib) # 安装动态链接库，默认为/usr/local/lib

add_executable(demo test/demo.cpp) # 生成一个名为 demo的可执行文件
target_link_libraries(demo zmq_component) # 链接 zmq_component 库
