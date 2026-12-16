# fish

## English introduction

> The Friendly Interactive SHell, a command-line interpreter designed to be user friendly.
> More information: <https://fishshell.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive shell session:

`fish`

- EN (no matching Chinese example): Start an interactive shell session without loading startup configs:

`fish --no-config`

- EN (no matching Chinese example): Execute specific commands:

`fish --command "{{echo 'fish is executed'}}"`

- EN (no matching Chinese example): Execute a specific script:

`fish {{path/to/script.fish}}`

- EN (no matching Chinese example): Check a specific script for syntax errors:

`fish --no-execute {{path/to/script.fish}}`

- EN (no matching Chinese example): Execute specific commands from `stdin`:

`{{echo "echo 'fish is executed'"}} | fish`

- EN (no matching Chinese example): Start an interactive shell session in private mode, where the shell does not access old history or save new history:

`fish --private`

- EN (no matching Chinese example): Define and export an environmental variable that persists across shell restarts (builtin):

`set --universal --export {{variable_name}} {{variable_value}}`
