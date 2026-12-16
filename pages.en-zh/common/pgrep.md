# pgrep

## English introduction

> Find or signal processes by name.
> More information: <https://www.man7.org/linux/man-pages/man1/pkill.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Return PIDs of any running processes with a matching command string:

`pgrep {{process_name}}`

- EN (no matching Chinese example): Search for processes including their command-line options:

`pgrep --full "{{process_name}} {{parameter}}"`

- EN (no matching Chinese example): Search for processes run by a specific user:

`pgrep --euid root {{process_name}}`
