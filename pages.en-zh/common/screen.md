# screen

## English introduction

> Hold a session open on a remote server. Manage multiple windows with a single SSH connection.
> See also `tmux` and `zellij`.
> More information: <https://manned.org/screen>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a new screen session:

`screen`

- EN (no matching Chinese example): Start a new named screen session:

`screen -S {{session_name}}`

- EN (no matching Chinese example): Start a new daemon and log the output to `screenlog.x`:

`screen -dmLS {{session_name}} {{command}}`

- EN (no matching Chinese example): Show open screen sessions:

`screen -ls`

- EN (no matching Chinese example): Reattach to an open screen:

`screen -r {{session_name}}`

- EN (no matching Chinese example): Detach from inside a screen:

`Ctrl + A, D`

- EN (no matching Chinese example): Kill the current screen session:

`Ctrl + A, K`

- EN (no matching Chinese example): Kill a detached screen:

`screen -X -S {{session_name}} quit`
