# iperf

## English introduction

> Measure network bandwidth between computers.
> More information: <https://iperf.fr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run on server:

`iperf -s`

- EN (no matching Chinese example): Run on server using UDP mode and set server port to listen on 5001:

`iperf -u -s -p {{5001}}`

- EN (no matching Chinese example): Run on client:

`iperf -c {{server_address}}`

- EN (no matching Chinese example): Run on client every 2 seconds:

`iperf -c {{server_address}} -i {{2}}`

- EN (no matching Chinese example): Run on client with 5 parallel threads:

`iperf -c {{server_address}} -P {{5}}`

- EN (no matching Chinese example): Run on client using UDP mode:

`iperf -u -c {{server_address}} -p {{5001}}`
