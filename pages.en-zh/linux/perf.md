# perf

## English introduction

> Framework for Linux performance counter measurements.
> More information: <https://perf.wiki.kernel.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display basic performance counter stats for a command:

`perf stat {{gcc hello.c}}`

- EN (no matching Chinese example): Display system-wide real-time performance counter profile:

`sudo perf top`

- EN (no matching Chinese example): Run a command and record its profile into `perf.data`:

`sudo perf record {{command}}`

- EN (no matching Chinese example): Record the profile of an existing process into `perf.data`:

`sudo perf record -p {{pid}}`

- EN (no matching Chinese example): Read `perf.data` (created by `perf record`) and display the profile:

`sudo perf report`
