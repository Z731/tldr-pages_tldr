# local

## English introduction

> Declare local variables and give them attributes.
> More information: <https://www.gnu.org/software/bash/manual/bash.html#Bash-Builtins>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Declare a string variable with the specified value:

`local {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare an integer variable with the specified value:

`local -i {{variable}}="{{value}}"`

- EN (no matching Chinese example): Declare an array variable with the specified value:

`local {{variable}}=({{item_a item_b item_c}})`

- EN (no matching Chinese example): Declare an associative array variable with the specified value:

`local -A {{variable}}=({{[key_a]=item_a [key_b]=item_b [key_c]=item_c}})`

- EN (no matching Chinese example): Declare a readonly variable with the specified value:

`local -r {{variable}}="{{value}}"`
