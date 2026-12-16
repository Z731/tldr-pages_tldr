# noti

## English introduction

> Monitor a process and trigger a banner notification.
> More information: <https://github.com/variadico/noti>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a notification when tar finishes compressing files:

`noti {{tar -cjf example.tar.bz2 example/}}`

- EN (no matching Chinese example): Display a notification even when you put it after the command to watch:

`{{command_to_watch}}; noti`

- EN (no matching Chinese example): Monitor a process by PID and trigger a notification when the PID disappears:

`noti -w {{process_id}}`
