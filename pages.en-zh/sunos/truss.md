# truss

## English introduction

> Troubleshooting tool for tracing system calls.
> SunOS equivalent of strace.
> More information: <https://www.unix.com/man-page/linux/1/truss>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start tracing a program by executing it, following all child processes:

`truss -f {{program}}`

- EN (no matching Chinese example): Start tracing a specific process by its PID:

`truss -p {{pid}}`

- EN (no matching Chinese example): Start tracing a program by executing it, showing arguments and environment variables:

`truss -a -e {{program}}`

- EN (no matching Chinese example): Count time, calls, and errors for each system call and report a summary on program exit:

`truss -c -p {{pid}}`

- EN (no matching Chinese example): Trace a process filtering output by system call:

`truss -p {{pid}} -t {{system_call_name}}`
