# update-alternatives

## English introduction

> A convenient tool for maintaining symbolic links to determine default commands.
> More information: <https://manned.org/update-alternatives>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a symbolic link:

`sudo update-alternatives --install {{path/to/symlink}} {{command_name}} {{path/to/command_binary}} {{priority}}`

- EN (no matching Chinese example): Configure a symbolic link for `java`:

`sudo update-alternatives --config {{java}}`

- EN (no matching Chinese example): Remove a symbolic link:

`sudo update-alternatives --remove {{java}} {{/opt/java/jdk1.8.0_102/bin/java}}`

- EN (no matching Chinese example): Display information about a specified command:

`update-alternatives --display {{java}}`

- EN (no matching Chinese example): Display all commands and their current selection:

`update-alternatives --get-selections`
