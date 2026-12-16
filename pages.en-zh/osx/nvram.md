# nvram

## English introduction

> Manipulate firmware variables.
> More information: <https://ss64.com/osx/nvram.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): [p]rint all the variables stored in the NVRAM:

`nvram -p`

- EN (no matching Chinese example): [p]rint all the variables stored in the NVRAM using [x]ML format:

`nvram -xp`

- EN (no matching Chinese example): Modify the value of a firmware variable:

`sudo nvram {{name}}="{{value}}"`

- EN (no matching Chinese example): [d]elete a firmware variable:

`sudo nvram -d {{name}}`

- EN (no matching Chinese example): [c]lear all the firmware variables:

`sudo nvram -c`

- EN (no matching Chinese example): Set a firmware variable from a specific [x]ML [f]ile:

`sudo nvram -xf {{path/to/file.xml}}`
