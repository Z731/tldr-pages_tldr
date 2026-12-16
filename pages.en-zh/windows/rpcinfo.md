# rpcinfo

## English introduction

> List programs via RPC on remote computers.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/rpcinfo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all programs registered on the local computer:

`rpcinfo`

- EN (no matching Chinese example): List all programs registered on a remote computer:

`rpcinfo /p {{computer_name}}`

- EN (no matching Chinese example): Call a specific program on a remote computer using TCP:

`rpcinfo /t {{computer_name}} {{program_name}}`

- EN (no matching Chinese example): Call a specific program on a remote computer using UDP:

`rpcinfo /u {{computer_name}} {{program_name}}`
