# speedtest

## English introduction

> Official command-line interface for testing internet bandwidth using https://speedtest.net.
> Note: some platforms link `speedtest` to `speedtest-cli`. If some of the examples in this page don't work, see `speedtest-cli`.
> More information: <https://www.speedtest.net/apps/cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a speed test:

`speedtest`

- EN (no matching Chinese example): Run a speed test and specify the unit of the output:

`speedtest --unit={{auto-decimal-bits|auto-decimal-bytes|auto-binary-bits|auto-binary-bytes}}`

- EN (no matching Chinese example): Run a speed test and specify the output format:

`speedtest --format={{human-readable|csv|tsv|json|jsonl|json-pretty}}`

- EN (no matching Chinese example): Run a speed test and specify the number of decimal points to use (0 to 8, defaults to 2):

`speedtest --precision={{precision}}`

- EN (no matching Chinese example): Run a speed test and print its progress (only available for output format `human-readable` and `json`):

`speedtest --progress={{yes|no}}`

- EN (no matching Chinese example): List all `speedtest.net` servers, sorted by distance:

`speedtest --servers`

- EN (no matching Chinese example): Run a speed test to a specific `speedtest.net` server:

`speedtest --server-id={{server_id}}`
