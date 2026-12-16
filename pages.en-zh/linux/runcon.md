# runcon

## English introduction

> Run a program in a different SELinux security context.
> With neither context nor command, print the current security context.
> More information: <https://www.gnu.org/software/coreutils/runcon>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Determine the current domain:

`runcon`

- EN (no matching Chinese example): Specify the domain to run a command in:

`runcon -t {{domain}}_t {{command}}`

- EN (no matching Chinese example): Specify the context role to run a command with:

`runcon -r {{role}}_r {{command}}`

- EN (no matching Chinese example): Specify the full context to run a command with:

`runcon {{user}}_u:{{role}}_r:{{domain}}_t {{command}}`
