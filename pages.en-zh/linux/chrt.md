# chrt

## English introduction

> Manipulate the real-time attributes of a process.
> More information: <https://man7.org/linux/man-pages/man1/chrt.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display attributes of a process:

`chrt --pid {{PID}}`

- EN (no matching Chinese example): Display attributes of all threads of a process:

`chrt --all-tasks --pid {{PID}}`

- EN (no matching Chinese example): Display the min/max priority values that can be used with `chrt`:

`chrt --max`

- EN (no matching Chinese example): Set the scheduling policy for a process:

`chrt --pid {{PID}} --{{deadline|idle|batch|rr|fifo|other}}`
