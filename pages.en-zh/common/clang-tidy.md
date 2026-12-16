# clang-tidy

## English introduction

> An LLVM-based C/C++ linter to find style violations, bugs and security flaws through static analysis.
> More information: <https://clang.llvm.org/extra/clang-tidy/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run default checks on a source file:

`clang-tidy {{path/to/file.cpp}}`

- EN (no matching Chinese example): Don't run any checks other than the `cppcoreguidelines` checks on a file:

`clang-tidy {{path/to/file.cpp}} -checks={{-*,cppcoreguidelines-*}}`

- EN (no matching Chinese example): List all available checks:

`clang-tidy -checks={{*}} -list-checks`

- EN (no matching Chinese example): Specify defines and includes as compilation options (after `--`):

`clang-tidy {{path/to/file.cpp}} -- -I{{my_project/include}} -D{{definitions}}`
