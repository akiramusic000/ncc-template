cmake_minimum_required(VERSION 3.10)
set(CMAKE_C_COMPILER ncc)

project(Template)
file(GLOB SOURCES "src/*.nc" "src/*.h")

set_property(SOURCE ${SOURCES} PROPERTY LANGUAGE C)

add_executable(template ${SOURCES})

set_target_properties(template PROPERTIES LINKER_LANGUAGE C)
