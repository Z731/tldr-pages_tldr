# svcs

## English introduction

> List information about running services.
> More information: <https://www.unix.com/man-page/linux/1/svcs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all running services:

`svcs`

- EN (no matching Chinese example): List services that are not running:

`svcs -vx`

- EN (no matching Chinese example): List information about a service:

`svcs apache`

- EN (no matching Chinese example): Show location of service log file:

`svcs -L apache`

- EN (no matching Chinese example): Display end of a service log file:

`tail $(svcs -L apache)`
