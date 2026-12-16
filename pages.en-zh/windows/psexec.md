# psexec

## English introduction

> Execute a command-line process on a remote machine.
> This is an advanced command and it might potentially be dangerous.
> More information: <https://learn.microsoft.com/en-us/sysinternals/downloads/psexec>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a command using `cmd` in a remote shell:

`psexec \\{{remote_host}} cmd`

- EN (no matching Chinese example): Execute a command on a remote host (pre-authenticated):

`psexec \\{{remote_host}} -u {{user_name}} -p {{password}}`

- EN (no matching Chinese example): Execute a command remotely and output the result to a file:

`psexec \\{{remote_host}} cmd /c {{command}} -an ^>{{path/to/file.txt}}`

- EN (no matching Chinese example): Execute a program to interact with users:

`psexec \\{{remote_host}} -d -i {{program_name}}`

- EN (no matching Chinese example): Display the IP configuration of the remote host:

`psexec \\{{remote_host}} ipconfig /all`
