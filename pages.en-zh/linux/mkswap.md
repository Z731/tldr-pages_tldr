# mkswap

## English introduction

> Sets up a Linux swap area on a device or in a file.
> More information: <https://manned.org/mkswap>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Setup a given partition as swap area:

`sudo mkswap {{/dev/sdb7}}`

- EN (no matching Chinese example): Use a given file as swap area:

`sudo mkswap {{path/to/file}}`

- EN (no matching Chinese example): Check a partition for bad blocks before creating the swap area:

`sudo mkswap -c {{/dev/sdb7}}`

- EN (no matching Chinese example): Specify a label for the file (to allow `swapon` to use the label):

`sudo mkswap -L {{swap1}} {{path/to/file}}`
