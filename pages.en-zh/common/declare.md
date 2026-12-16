# declare

## English introduction

> Declare variables and give them attributes.
> More information: <https://www.gnu.org/software/bash/manual/bash.html#Bash-Builtins>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Declare a string variable with the specified value:

`declare {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare an integer variable with the specified value:

`declare -i {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare an array variable with the specified value:

`declare -a {{variable}}=({{item_a item_b item_c}})`

- EN (no matching Chinese example): Declare an associative array variable with the specified value:

`declare -A {{variable}}=({{[key_a]=item_a [key_b]=item_b [key_c]=item_c}})`

- EN (no matching Chinese example): Declare a readonly string variable with the specified value:

`declare -r {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare a global variable within a function with the specified value:

`declare -g {{variable}}="{{value}}"`
