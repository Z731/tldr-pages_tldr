# sysbench

## English introduction

> Benchmark a System's CPU, IO and memory.
> More information: <https://github.com/akopytov/sysbench/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a CPU benchmark with 1 thread for 10 seconds:

`sysbench cpu run`

- EN (no matching Chinese example): Run a CPU benchmark with multiple threads for a specified time:

`sysbench --threads={{number_of_threads}} --time={{seconds}}`

- EN (no matching Chinese example): Run a memory benchmark with 1 thread for 10 seconds:

`sysbench memory run`

- EN (no matching Chinese example): Prepare a filesystem-level read benchmark:

`sysbench fileio prepare`

- EN (no matching Chinese example): Run a filesystem-level benchmark:

`sysbench --file-test-mode={{rndrd|rndrw|rndwr|seqrd|seqrewr|seqwr}} fileio run`
