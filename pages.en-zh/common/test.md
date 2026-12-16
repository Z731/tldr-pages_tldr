# test

## English introduction

> Check file types and compare values.
> Returns 0 if the condition evaluates to true, 1 if it evaluates to false.
> More information: <https://www.gnu.org/software/coreutils/test>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Test if a given variable is equal to a given string:

`test "{{$MY_VAR}}" == "{{/bin/zsh}}"`

- EN (no matching Chinese example): Test if a given variable is empty:

`test -z "{{$GIT_BRANCH}}"`

- EN (no matching Chinese example): Test if a file exists:

`test -f "{{path/to/file_or_directory}}"`

- EN (no matching Chinese example): Test if a directory does not exist:

`test ! -d "{{path/to/directory}}"`

- EN (no matching Chinese example): If A is true, then do B, or C in the case of an error (notice that C may run even if A fails):

`test {{condition}} && {{echo "true"}} || {{echo "false"}}`
