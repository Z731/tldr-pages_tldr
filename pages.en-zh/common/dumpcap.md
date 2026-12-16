# dumpcap

## English introduction

> A network traffic dump tool.
> More information: <https://www.wireshark.org/docs/man-pages/dumpcap.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display available interfaces:

`dumpcap --list-interfaces`

- EN (no matching Chinese example): Capture packets on a specific interface:

`dumpcap --interface {{1}}`

- EN (no matching Chinese example): Capture packets to a specific location:

`dumpcap --interface {{1}} -w {{path/to/output_file.pcapng}}`

- EN (no matching Chinese example): Write to a ring buffer with a specific max file limit of a specific size:

`dumpcap --interface {{1}} -w {{path/to/output_file.pcapng}} --ring-buffer filesize:{{500000}} --ring-buffer files:{{10}}`
