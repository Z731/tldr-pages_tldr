# wmctrl

## English introduction

> CLI for X Window Manager.
> More information: <https://manned.org/wmctrl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all windows, managed by the window manager:

`wmctrl -l`

- EN (no matching Chinese example): Switch to the first window whose (partial) title matches:

`wmctrl -a {{window_title}}`

- EN (no matching Chinese example): Move a window to the current workspace, raise it and give it focus:

`wmctrl -R {{window_title}}`

- EN (no matching Chinese example): Switch to a workspace:

`wmctrl -s {{workspace_number}}`

- EN (no matching Chinese example): Select a window and toggle fullscreen:

`wmctrl -r {{window_title}} -b toggle,fullscreen`

- EN (no matching Chinese example): Select a window a move it to a workspace:

`wmctrl -r {{window_title}} -t {{workspace_number}}`
