# semanage

## English introduction

> SELinux Policy Management tool.
> More information: <https://manned.org/semanage>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Output local customizations:

`semanage -S {{store}} -o {{path/to/output_file}}`

- EN (no matching Chinese example): Take a set of commands from a specified file and load them in a single transaction:

`semanage -S {{store}} -i {{path/to/input_file}}`

- EN (no matching Chinese example): Manage booleans. Booleans allow the administrator to modify the confinement of processes based on the current configuration:

`semanage boolean -S {{store}} {{--delete|--modify|--list|--noheading|--deleteall}} {{-on|-off}} -F {{boolean|boolean_file}}`

- EN (no matching Chinese example): Manage policy modules:

`semanage module -S {{store}} {{--add|--delete|--list|--modify}} {{--enable|--disable}} {{module_name}}`

- EN (no matching Chinese example): Disable/Enable dontaudit rules in policy:

`semanage dontaudit -S {{store}} {{on|off}}`
