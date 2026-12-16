# lslocks

## English introduction

> List local system locks.
> More information: <https://manned.org/lslocks>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all local system locks:

`lslocks`

- EN (no matching Chinese example): List locks with defined column headers:

`lslocks --output {{PID}},{{COMMAND}},{{PATH}}`

- EN (no matching Chinese example): List locks producing a raw output (no columns), and without column headers:

`lslocks --raw --noheadings`

- EN (no matching Chinese example): List locks by PID input:

`lslocks --pid {{PID}}`

- EN (no matching Chinese example): List locks with JSON output to `stdout`:

`lslocks --json`
