# fswatch

## English introduction

> A cross-platform file change monitor.
> More information: <https://emcrisostomo.github.io/fswatch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a Bash command on file creation, update or deletion:

`fswatch {{path/to/file}} | xargs -n 1 {{bash_command}}`

- EN (no matching Chinese example): Watch one or more files and/or directories:

`fswatch {{path/to/file}} {{path/to/directory}} {{path/to/another_directory/**/*.js}} | xargs -n 1 {{bash_command}}`

- EN (no matching Chinese example): Print the absolute paths of the changed files:

`fswatch {{path/to/directory}} | xargs -n 1 -I {} echo {}`

- EN (no matching Chinese example): Filter by event type:

`fswatch --event {{Updated|Deleted|Created}} {{path/to/directory}} | xargs -n 1 {{bash_command}}`
