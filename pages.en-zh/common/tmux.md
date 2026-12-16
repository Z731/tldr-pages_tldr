# tmux

## English introduction

> Terminal multiplexer. It allows multiple sessions with windows, panes, and more.
> See also `zellij` and `screen`.
> More information: <https://github.com/tmux/tmux>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a new session:

`tmux`

- EN (no matching Chinese example): Start a new named session:

`tmux new -s {{name}}`

- EN (no matching Chinese example): List existing sessions:

`tmux ls`

- EN (no matching Chinese example): Attach to the most recently used session:

`tmux attach`

- EN (no matching Chinese example): Detach from the current session (inside a tmux session):

`Ctrl-B d`

- EN (no matching Chinese example): Create a new window (inside a tmux session):

`Ctrl-B c`

- EN (no matching Chinese example): Switch between sessions and windows (inside a tmux session):

`Ctrl-B w`

- EN (no matching Chinese example): Kill a session by name:

`tmux kill-session -t {{name}}`
