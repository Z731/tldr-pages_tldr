# dash

## English introduction

> Debian Almquist Shell, a modern, POSIX-compliant implementation of `sh` (not Bash-compatible).
> More information: <https://manned.org/dash>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive shell session:

`dash`

- EN (no matching Chinese example): Execute specific [c]ommands:

`dash -c "{{echo 'dash is executed'}}"`

- EN (no matching Chinese example): Execute a specific script:

`dash {{path/to/script.sh}}`

- EN (no matching Chinese example): Check a specific script for syntax errors:

`dash -n {{path/to/script.sh}}`

- EN (no matching Chinese example): Execute a specific script while printing each command before executing it:

`dash -x {{path/to/script.sh}}`

- EN (no matching Chinese example): Execute a specific script and stop at the first [e]rror:

`dash -e {{path/to/script.sh}}`

- EN (no matching Chinese example): Execute specific commands from `stdin`:

`{{echo "echo 'dash is executed'"}} | dash`
