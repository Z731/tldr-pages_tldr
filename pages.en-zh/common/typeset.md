# typeset

## English introduction

> Declare variables and give them attributes.
> More information: <https://www.gnu.org/software/bash/manual/bash.html#Bash-Builtins>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Declare a string variable with the specified value:

`typeset {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare an integer variable with the specified value:

`typeset -i {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare an array variable with the specified value:

`typeset {{variable}}=({{item_a item_b item_c}})`

- EN (no matching Chinese example): Declare an associative array variable with the specified value:

`typeset -A {{variable}}=({{[key_a]=item_a [key_b]=item_b [key_c]=item_c}})`

- EN (no matching Chinese example): Declare a readonly variable with the specified value:

`typeset -r {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare a global variable within a function with the specified value:

`typeset -g {{variable}}="{{value}}"`
