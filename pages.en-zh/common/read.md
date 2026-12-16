# read

## English introduction

> BASH builtin for retrieving data from standard input.
> More information: <https://manned.org/read.1p>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Store data that you type from the keyboard:

`read {{variable}}`

- EN (no matching Chinese example): Store each of the next lines you enter as values of an array:

`read -a {{array}}`

- EN (no matching Chinese example): Specify the number of maximum characters to be read:

`read -n {{character_count}} {{variable}}`

- EN (no matching Chinese example): Use a specific character as a delimiter instead of a new line:

`read -d {{new_delimiter}} {{variable}}`

- EN (no matching Chinese example): Do not let backslash (\\) act as an escape character:

`read -r {{variable}}`

- EN (no matching Chinese example): Display a prompt before the input:

`read -p "{{Enter your input here: }}" {{variable}}`

- EN (no matching Chinese example): Do not echo typed characters (silent mode):

`read -s {{variable}}`

- EN (no matching Chinese example): Read `stdin` and perform an action on every line:

`while read line; do echo "$line"; done`
