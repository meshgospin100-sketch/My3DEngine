cmake_minimum_required(VERSION 3.16)
project(My3DEngine VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

file(GLOB_RECURSE ENGINE_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp")

if(ANDROID)
    set(TARGET_NAME main)
    add_library(${TARGET_NAME} SHARED ${ENGINE_SOURCES})
    target_link_libraries(${TARGET_NAME} PRIVATE SDL2 GLESv3 EGL android log)
else()
    set(TARGET_NAME ${PROJECT_NAME})
    add_executable(${TARGET_NAME} ${ENGINE_SOURCES})
    find_package(SDL2 REQUIRED)
    find_library(GLES3_LIBRARY GLESv3 REQUIRED)
    find_library(EGL_LIBRARY EGL REQUIRED)
    target_link_libraries(${TARGET_NAME} PRIVATE SDL2::SDL2 ${GLES3_LIBRARY} ${EGL_LIBRARY})
endif()

target_include_directories(${TARGET_NAME} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
