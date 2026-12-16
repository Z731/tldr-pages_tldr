# pyinfra

## English introduction

> Automates infrastructure at a large scale.
> More information: <https://docs.pyinfra.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a command over SSH:

`pyinfra {{target_ip_address}} exec -- {{command_name_and_arguments}}`

- EN (no matching Chinese example): Execute contents of a deploy file on a list of targets:

`pyinfra {{path/to/target_list.py}} {{path/to/deploy.py}}`

- EN (no matching Chinese example): Execute commands on locally:

`pyinfra @local {{path/to/deploy.py}}`

- EN (no matching Chinese example): Execute commands over Docker:

`pyinfra @docker/{{container}} {{path/to/deploy.py}}`
