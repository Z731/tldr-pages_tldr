# gcov

## English introduction

> Code coverage analysis and profiling tool that discovers untested parts of a program.
> Also displays a copy of source code annotated with execution frequencies of code segments.
> More information: <https://gcc.gnu.org/onlinedocs/gcc/Invoking-Gcov.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a coverage report named `file.cpp.gcov`:

`gcov {{path/to/file.cpp}}`

- EN (no matching Chinese example): Write individual execution counts for every basic block:

`gcov --all-blocks {{path/to/file.cpp}}`

- EN (no matching Chinese example): Write branch frequencies to the output file and print summary information to `stdout` as a percentage:

`gcov --branch-probabilities {{path/to/file.cpp}}`

- EN (no matching Chinese example): Write branch frequencies as the number of branches taken, rather than the percentage:

`gcov --branch-counts {{path/to/file.cpp}}`

- EN (no matching Chinese example): Do not create a `gcov` output file:

`gcov --no-output {{path/to/file.cpp}}`

- EN (no matching Chinese example): Write file level as well as function level summaries:

`gcov --function-summaries {{path/to/file.cpp}}`
