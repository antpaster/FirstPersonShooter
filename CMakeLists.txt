# mkdir build
# cd build
# cmake ..
# cmake --build .
cmake_minimum_required(VERSION 3.10)
project(FPS)

set(CMAKE_CXX_STANDARD 17)

# GLFW
add_subdirectory(external/glfw)

# GLAD
add_library(glad external/glad/src/glad.c)
target_include_directories(glad PUBLIC external/glad/include)

# glm
include_directories(external/glm)

# Main executable
add_executable(FPS src/main.cpp)

target_link_libraries(FPS glfw glad)
