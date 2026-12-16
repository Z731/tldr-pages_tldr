# cmake

## English introduction

> Cross-platform build automation system, that generates recipes for native build systems.
> More information: <https://cmake.org/cmake/help/latest/manual/cmake.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a build recipe in the current directory with `CMakeLists.txt` from a project directory:

`cmake {{path/to/project_directory}}`

- EN (no matching Chinese example): Generate a build recipe, with build type set to `Release` with CMake variable:

`cmake {{path/to/project_directory}} -D {{CMAKE_BUILD_TYPE=Release}}`

- EN (no matching Chinese example): Use a generated recipe in a given directory to build artifacts:

`cmake --build {{path/to/build_directory}}`

- EN (no matching Chinese example): Install the build artifacts into `/usr/local/` and strip debugging symbols:

`cmake --install {{path/to/build_directory}} --strip`

- EN (no matching Chinese example): Install the build artifacts using the custom prefix for paths:

`cmake --install {{path/to/build_directory}} --strip --prefix {{path/to/directory}}`

- EN (no matching Chinese example): Run a custom build target:

`cmake --build {{path/to/build_directory}} --target {{target_name}}`
