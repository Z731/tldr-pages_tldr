# hyperfine

## English introduction

> A command-line benchmarking tool.
> More information: <https://github.com/sharkdp/hyperfine/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a basic benchmark, performing at least 10 runs:

`hyperfine '{{make}}'`

- EN (no matching Chinese example): Run a comparative benchmark:

`hyperfine '{{make target1}}' '{{make target2}}'`

- EN (no matching Chinese example): Change minimum number of benchmarking runs:

`hyperfine --min-runs {{7}} '{{make}}'`

- EN (no matching Chinese example): Perform benchmark with warmup:

`hyperfine --warmup {{5}} '{{make}}'`

- EN (no matching Chinese example): Run a command before each benchmark run (to clear caches, etc.):

`hyperfine --prepare '{{make clean}}' '{{make}}'`

- EN (no matching Chinese example): Run a benchmark where a single parameter changes for each run:

`hyperfine --prepare '{{make clean}}' --parameter-scan {{num_threads}} {{1}} {{10}} '{{make -j {num_threads}}}'`
