# trace-cmd

## English introduction

> Utility to interact with the Ftrace Linux kernel internal tracer.
> This utility only runs as root.
> More information: <https://manned.org/trace-cmd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the status of tracing system:

`trace-cmd stat`

- EN (no matching Chinese example): List available tracers:

`trace-cmd list -t`

- EN (no matching Chinese example): Start tracing with a specific plugin:

`trace-cmd start -p {{timerlat|osnoise|hwlat|blk|mmiotrace|function_graph|wakeup_dl|wakeup_rt|wakeup|function|nop}}`

- EN (no matching Chinese example): View the trace output:

`trace-cmd show`

- EN (no matching Chinese example): Stop the tracing but retain the buffers:

`trace-cmd stop`

- EN (no matching Chinese example): Clear the trace buffers:

`trace-cmd clear`

- EN (no matching Chinese example): Clear the trace buffers and stop tracing:

`trace-cmd reset`
