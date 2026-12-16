# watchexec

## English introduction

> Run arbitrary commands when files change.
> More information: <https://github.com/watchexec/watchexec>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Call `ls -la` when any file in the current directory changes:

`watchexec -- {{ls -la}}`

- EN (no matching Chinese example): Run `make` when any JavaScript, CSS and HTML files in the current directory change:

`watchexec --exts {{js,css,html}} make`

- EN (no matching Chinese example): Run `make` when any file in the `lib` or `src` subdirectories change:

`watchexec --watch {{lib}} --watch {{src}} {{make}}`

- EN (no matching Chinese example): Call/restart `my_server` when any file in the current directory change, sending `SIGKILL` to stop the child process:

`watchexec --restart --signal {{SIGKILL}} {{my_server}}`
