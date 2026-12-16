# pidstat

## English introduction

> Show system resource usage, including CPU, memory, IO etc.
> More information: <https://manned.org/pidstat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show CPU statistics at a 2 second interval for 10 times:

`pidstat {{2}} {{10}}`

- EN (no matching Chinese example): Show page faults and memory utilization:

`pidstat -r`

- EN (no matching Chinese example): Show input/output usage per process id:

`pidstat -d`

- EN (no matching Chinese example): Show information on a specific PID:

`pidstat -p {{PID}}`

- EN (no matching Chinese example): Show memory statistics for all processes whose command name include "fox" or "bird":

`pidstat -C "{{fox|bird}}" -r -p ALL`
