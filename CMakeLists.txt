cmake_minimum_required(VERSION 3.31)
project(MeuAppSFML3 VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 20)

include(FetchContent)
FetchContent_Declare(
        sfml
        GIT_REPOSITORY https://github.com/SFML/SFML.git
        GIT_TAG        3.0.0
)

FetchContent_MakeAvailable(sfml)

add_executable(MeuAppSFML3 main.cpp)

target_link_libraries(MeuAppSFML3 PRIVATE sfml-graphics)
