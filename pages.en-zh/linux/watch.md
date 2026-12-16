# watch

## English introduction

> Execute a command repeatedly, and monitor the output in full-screen mode.
> More information: <https://manned.org/watch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Monitor files in the current directory:

`watch {{ls}}`

- EN (no matching Chinese example): Monitor disk space and highlight the changes:

`watch -d {{df}}`

- EN (no matching Chinese example): Monitor "node" processes, refreshing every 3 seconds:

`watch -n {{3}} "{{ps aux | grep node}}"`
