cmake_minimum_required(VERSION 3.16)

project(BehaviorTree LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

add_library(behavior_tree
    src/behavior_tree.cpp
)

target_include_directories(
    behavior_tree
    PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)