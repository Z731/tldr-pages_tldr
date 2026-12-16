# sysctl

## English introduction

> List and change kernel runtime variables.
> More information: <https://manned.org/sysctl.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show all available variables and their values:

`sysctl -a`

- EN (no matching Chinese example): Set a changeable kernel state variable:

`sysctl -w {{section.tunable}}={{value}}`

- EN (no matching Chinese example): Get currently open file handlers:

`sysctl fs.file-nr`

- EN (no matching Chinese example): Get limit for simultaneous open files:

`sysctl fs.file-max`

- EN (no matching Chinese example): Apply changes from `/etc/sysctl.conf`:

`sysctl -p`
