# mpstat

## English introduction

> Report CPU statistics.
> More information: <https://manned.org/mpstat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display CPU statistics every 2 seconds:

`mpstat {{2}}`

- EN (no matching Chinese example): Display 5 reports, one by one, at 2 second intervals:

`mpstat {{2}} {{5}}`

- EN (no matching Chinese example): Display 5 reports, one by one, from a given processor, at 2 second intervals:

`mpstat -P {{0}} {{2}} {{5}}`
