# qtile

## English introduction

> A full-featured, hackable tiling window manager written and configured in Python.
> More information: <https://docs.qtile.org/en/latest/manual/commands/shell/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start the window manager, if it is not running already (should ideally be run from `.xsession` or similar):

`qtile start`

- EN (no matching Chinese example): Check the configuration file for any compilation errors (default location is  `~/.config/qtile/config.py`):

`qtile check`

- EN (no matching Chinese example): Show current resource usage information:

`qtile top --force`

- EN (no matching Chinese example): Open the program `xterm` as a floating window on the group named `test-group`:

`qtile run-cmd --group {{test-group}} --float {{xterm}}`

- EN (no matching Chinese example): Restart the window manager:

`qtile cmd-obj --object cmd --function restart`
