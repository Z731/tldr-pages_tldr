# prstat

## English introduction

> Report active process statistics.
> More information: <https://www.unix.com/man-page/sunos/1m/prstat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Examine all processes and reports statistics sorted by CPU usage:

`prstat`

- EN (no matching Chinese example): Examine all processes and reports statistics sorted by memory usage:

`prstat -s rss`

- EN (no matching Chinese example): Report total usage summary for each user:

`prstat -t`

- EN (no matching Chinese example): Report microstate process accounting information:

`prstat -m`

- EN (no matching Chinese example): Print out a list of top 5 CPU using processes every second:

`prstat -c -n 5 -s cpu 1`
