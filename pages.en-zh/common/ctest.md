# ctest

## English introduction

> CMake test driver program.
> More information: <https://gitlab.kitware.com/cmake/community/wikis/doc/ctest/Testing-With-CTest>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run all tests defined in the CMake project, executing 4 jobs at a time in parallel:

`ctest -j{{4}} --output-on-failure`

- EN (no matching Chinese example): Show a list of available tests:

`ctest -N`

- EN (no matching Chinese example): Run a single test based on its name, or filter on a regular expression:

`ctest --output-on-failure -R '^{{test_name}}$'`
