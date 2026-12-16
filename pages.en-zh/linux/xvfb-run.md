# xvfb-run

## English introduction

> Run a command in a virtual X server environment.
> More information: <https://www.x.org/wiki/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run the specified command in a virtual X server:

`xvfb-run {{command}}`

- EN (no matching Chinese example): Try to get a free server number, if the default (99) is not available:

`xvfb-run --auto-servernum {{command}}`

- EN (no matching Chinese example): Pass arguments to the Xvfb server:

`xvfb-run --server-args "{{-screen 0 1024x768x24}}" {{command}}`
