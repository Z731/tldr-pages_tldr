# tcsh

## English introduction

> C shell with file name completion and command line editing.
> See also: `csh`.
> More information: <https://manned.org/tcsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive shell session:

`tcsh`

- EN (no matching Chinese example): Start an interactive shell session without loading startup configs:

`tcsh -f`

- EN (no matching Chinese example): Execute specific [c]ommands:

`tcsh -c "{{echo 'tcsh is executed'}}"`

- EN (no matching Chinese example): Execute a specific script:

`tcsh {{path/to/script.tcsh}}`

- EN (no matching Chinese example): Check a specific script for syntax errors:

`tcsh -n {{path/to/script.tcsh}}`

- EN (no matching Chinese example): Execute specific commands from `stdin`:

`{{echo "echo 'tcsh is executed'"}} | tcsh`
