# jc

## English introduction

> A utility to convert the output of multiple commands to JSON.
> More information: <https://github.com/kellyjonbrazil/jc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert command output to JSON via pipe:

`{{ifconfig}} | jc {{--ifconfig}}`

- EN (no matching Chinese example): Convert command output to JSON via magic syntax:

`jc {{ifconfig}}`

- EN (no matching Chinese example): Output pretty JSON via pipe:

`{{ifconfig}} | jc {{--ifconfig}} -p`

- EN (no matching Chinese example): Output pretty JSON via magic syntax:

`jc -p {{ifconfig}}`
