cmake_minimum_required(VERSION 3.16)

project(FileCopierLib LANGUAGES CXX)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core)

add_library(FileCopierLib SHARED
  FileCopierLib_global.h
  filecopierlib.cpp
  filecopierlib.h
)

target_link_libraries(FileCopierLib PRIVATE Qt${QT_VERSION_MAJOR}::Core)

target_compile_definitions(FileCopierLib PRIVATE FILECOPIERLIB_LIBRARY)
