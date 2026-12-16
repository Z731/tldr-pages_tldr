# unset

## English introduction

> Remove shell variables or functions.
> More information: <https://manned.org/unset>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Remove the variable `foo`, or if the variable doesn't exist, remove the function `foo`:

`unset {{foo}}`

- EN (no matching Chinese example): Remove the variables foo and bar:

`unset -v {{foo}} {{bar}}`

- EN (no matching Chinese example): Remove the function my_func:

`unset -f {{my_func}}`
