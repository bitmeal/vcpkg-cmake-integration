# to be included as common build and test facility by individual tests
set(CMAKE_CXX_STANDARD 11)
project(vcpkg-cmake-test-common VERSION 0.1.0)

## resolve dependencies
find_package(fmt REQUIRED)
find_package(spdlog REQUIRED)


## build test executables
add_executable(fmt_test test-fmt.cpp)
target_link_libraries(fmt_test fmt::fmt)

add_executable(spdlog_test test-spdlog.cpp)
target_include_directories(spdlog_test PRIVATE ${spdlog_INCLUDE_DIRS})
target_link_libraries(spdlog_test spdlog::spdlog)


## testing
enable_testing()

# test for exit code only
add_test(NAME fmt-test COMMAND fmt_test)
add_test(NAME spdlog-test COMMAND spdlog_test)
