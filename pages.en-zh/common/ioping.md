# ioping

## English introduction

> Monitor I/O latency in real time.
> More information: <https://github.com/koct9i/ioping>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show disk I/O latency using the default values and the current directory:

`ioping .`

- EN (no matching Chinese example): Measure latency on /tmp using 10 requests of 1 megabyte each:

`ioping -c 10 -s 1M /tmp`

- EN (no matching Chinese example): Measure disk seek rate on `/dev/sdX`:

`ioping -R {{/dev/sdX}}`

- EN (no matching Chinese example): Measure disk sequential speed on `/dev/sdX`:

`ioping -RL {{/dev/sdX}}`
