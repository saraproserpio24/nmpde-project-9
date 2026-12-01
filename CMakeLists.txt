cmake_minimum_required(VERSION 3.12.0)
project(fsi LANGUAGES CXX C)

include(../common/cmake-common.cmake)

add_executable(fsi src/main.cpp)
deal_ii_setup_target(fsi)