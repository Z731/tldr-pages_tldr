# debugfs

## English introduction

> An interactive ext2/ext3/ext4 filesystem debugger.
> More information: <https://manned.org/debugfs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open the filesystem in read only mode:

`debugfs {{/dev/sdXN}}`

- EN (no matching Chinese example): Open the filesystem in read write mode:

`debugfs -w {{/dev/sdXN}}`

- EN (no matching Chinese example): Read commands from a specified file, execute them and then exit:

`debugfs -f {{path/to/cmd_file}} {{/dev/sdXN}}`

- EN (no matching Chinese example): View the filesystem stats in debugfs console:

`stats`

- EN (no matching Chinese example): Close the filesystem:

`close -a`

- EN (no matching Chinese example): List all available commands:

`lr`
