# redis-benchmark

## English introduction

> A tool to benchmark a Redis server.
> More information: <https://redis.io/docs/reference/optimization/benchmarks/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run full benchmark:

`redis-benchmark`

- EN (no matching Chinese example): Run benchmark on a specific Redis server:

`redis-benchmark -h {{host}} -p {{port}} -a {{password}}`

- EN (no matching Chinese example): Run a subset of tests with default 100000 requests:

`redis-benchmark -h {{host}} -p {{port}} -t {{set,lpush}} -n {{100000}}`

- EN (no matching Chinese example): Run with a specific script:

`redis-benchmark -n {{100000}} script load "{{redis.call('set', 'foo', 'bar')}}"`

- EN (no matching Chinese example): Run benchmark by using 100000 [r]andom keys:

`redis-benchmark -t {{set}} -r {{100000}}`

- EN (no matching Chinese example): Run benchmark by using a [P]ipelining of 16 commands:

`redis-benchmark -n {{1000000}} -t {{set,get}} -P {{16}}`

- EN (no matching Chinese example): Run benchmark [q]uietly and only show query per seconds result:

`redis-benchmark -q`
