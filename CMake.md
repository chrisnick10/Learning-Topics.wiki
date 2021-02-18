### Common CMake Commands:
* message: prints given message
* cmake_minimum_required: sets minimum version of cmake to be used
* add_executable: adds executable target with given name
* add_library: adds a library target to be build from listed source files
* add_subdirectory: adds a subdirectory to build

### Environment Variables
You can set environment variables with set()

`
set(CMAKE_CXX_FLAGS "-Wall")
`

or, best practice to append to existing CMAKE_CXX_FLAGS

`
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall")
`

### Common CMake Variables
* CMAKE_BINARY_DIR: full path to top level of build tree and binary output folder
* CMAKE_HOME_DIRECTORY: path to top of source tree
* CMAKE_SOURCE_DIR: full path to top level of source tree
* CMAKE_INCLUDE_PATH: path used to find file,path

