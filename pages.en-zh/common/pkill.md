# pkill

## English introduction

> Signal process by name.
> Mostly used for stopping processes.
> More information: <https://www.man7.org/linux/man-pages/man1/pkill.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Kill all processes which match:

`pkill "{{process_name}}"`

- EN (no matching Chinese example): Kill all processes which match their full command instead of just the process name:

`pkill -f "{{command_name}}"`

- EN (no matching Chinese example): Force kill matching processes (can't be blocked):

`pkill -9 "{{process_name}}"`

- EN (no matching Chinese example): Send SIGUSR1 signal to processes which match:

`pkill -USR1 "{{process_name}}"`

- EN (no matching Chinese example): Kill the main `firefox` process to close the browser:

`pkill --oldest "{{firefox}}"`
