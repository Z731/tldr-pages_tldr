# lxi

## English introduction

> Control LXI compatible instruments such as oscilloscopes.
> More information: <https://github.com/lxi-tools/lxi-tools>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Discover LXI devices on available networks:

`lxi discover`

- EN (no matching Chinese example): Capture a screenshot, detecting a plugin automatically:

`lxi screenshot --address {{ip_address}}`

- EN (no matching Chinese example): Capture a screenshot using a specified plugin:

`lxi screenshot --address {{ip_address}} --plugin {{rigol-1000z}}`

- EN (no matching Chinese example): Send an SCPI command to an instrument:

`lxi scpi --address {{ip_address}} "{{*IDN?}}"`

- EN (no matching Chinese example): Run a benchmark for request and response performance:

`lxi benchmark --address {{ip_address}}`
