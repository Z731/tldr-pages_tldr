# xonsh

## English introduction

> Python-powered, cross-platform, Unix-gazing shell.
> Write and mix sh/Python code in Xonsh (pronounced conch).
> More information: <https://xon.sh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive shell session:

`xonsh`

- EN (no matching Chinese example): Execute a single command and then exit:

`xonsh -c "{{command}}"`

- EN (no matching Chinese example): Run commands from a script file and then exit:

`xonsh {{path/to/script_file.xonsh}}`

- EN (no matching Chinese example): Define environment variables for the shell process:

`xonsh -D{{name1}}={{value1}} -D{{name2}}={{value2}}`

- EN (no matching Chinese example): Load the specified `.xonsh` or `.json` configuration files:

`xonsh --rc {{path/to/file1.xonsh}} {{path/to/file2.json}}`

- EN (no matching Chinese example): Skip loading the `.xonshrc` configuration file:

`xonsh --no-rc`
