# sar

## English introduction

> Monitor performance of various Linux subsystems.
> More information: <https://manned.org/sar>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Report I/O and transfer rate issued to physical devices, one per second (press CTRL+C to quit):

`sar -b {{1}}`

- EN (no matching Chinese example): Report a total of 10 network device statistics, one per 2 seconds:

`sar -n DEV {{2}} {{10}}`

- EN (no matching Chinese example): Report CPU utilization, one per 2 seconds:

`sar -u ALL {{2}}`

- EN (no matching Chinese example): Report a total of 20 memory utilization statistics, one per second:

`sar -r ALL {{1}} {{20}}`

- EN (no matching Chinese example): Report the run queue length and load averages, one per second:

`sar -q {{1}}`

- EN (no matching Chinese example): Report paging statistics, one per 5 seconds:

`sar -B {{5}}`
