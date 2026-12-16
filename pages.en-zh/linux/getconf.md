# getconf

## English introduction

> Get configuration values from your Linux system.
> More information: <https://manned.org/getconf.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List [a]ll configuration values available:

`getconf -a`

- EN (no matching Chinese example): List the configuration values for a specific directory:

`getconf -a {{path/to/directory}}`

- EN (no matching Chinese example): Check if your linux system is a 32-bit or 64-bit:

`getconf LONG_BIT`

- EN (no matching Chinese example): Check how many processes the current user can run at once:

`getconf CHILD_MAX`

- EN (no matching Chinese example): List every configuration value and then find patterns with the grep command (i.e every value with MAX in it):

`getconf -a | grep MAX`
