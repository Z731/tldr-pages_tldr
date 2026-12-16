# httpflow

## English introduction

> A command-line utility to capture and dump HTTP streams.
> More information: <https://github.com/six-ddc/httpflow>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Capture traffic on all interfaces:

`httpflow -i {{any}}`

- EN (no matching Chinese example): Use a bpf-style capture to filter the results:

`httpflow {{host httpbin.org or host baidu.com}}`

- EN (no matching Chinese example): Use a regular expression to filter requests by URLs:

`httpflow -u '{{regular_expression}}'`

- EN (no matching Chinese example): Read packets from pcap format binary file:

`httpflow -r {{out.cap}}`

- EN (no matching Chinese example): Write the output to a directory:

`httpflow -w {{path/to/directory}}`
