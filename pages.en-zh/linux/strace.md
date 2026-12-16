# strace

## English introduction

> Troubleshooting tool for tracing system calls.
> More information: <https://manned.org/strace>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start tracing a specific process by its PID:

`strace -p {{pid}}`

- EN (no matching Chinese example): Trace a process and filter output by system call:

`strace -p {{pid}} -e {{system_call_name}}`

- EN (no matching Chinese example): Count time, calls, and errors for each system call and report a summary on program exit:

`strace -p {{pid}} -c`

- EN (no matching Chinese example): Show the time spent in every system call:

`strace -p {{pid}} -T`

- EN (no matching Chinese example): Start tracing a program by executing it:

`strace {{program}}`

- EN (no matching Chinese example): Start tracing file operations of a program:

`strace -e trace=file {{program}}`
