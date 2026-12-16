# promtool

## English introduction

> Tooling for the Prometheus monitoring system.
> More information: <https://prometheus.io/docs/prometheus/latest/getting_started/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check if the config files are valid or not (if present report errors):

`promtool check config {{config_file.yml}}`

- EN (no matching Chinese example): Check if the rule files are valid or not (if present report errors):

`promtool check rules {{rules_file.yml}}`

- EN (no matching Chinese example): Pass Prometheus metrics over `stdin` to check them for consistency and correctness:

`curl --silent {{https://example.com:9090/metrics/}} | promtool check metrics`

- EN (no matching Chinese example): Unit tests for rules config:

`promtool test rules {{test_file.yml}}`
