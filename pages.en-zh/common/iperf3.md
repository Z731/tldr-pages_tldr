# iperf3

## English introduction

> Traffic generator for testing network bandwidth.
> More information: <https://iperf.fr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run iperf3 as a server:

`iperf3 -s`

- EN (no matching Chinese example): Run an iperf3 server on a specific port:

`iperf3 -s -p {{port}}`

- EN (no matching Chinese example): Start bandwidth test:

`iperf3 -c {{server}}`

- EN (no matching Chinese example): Run iperf3 in multiple parallel streams:

`iperf3 -c {{server}} -P {{streams}}`

- EN (no matching Chinese example): Reverse direction of the test. Server sends data to the client:

`iperf3 -c {{server}} -R`
