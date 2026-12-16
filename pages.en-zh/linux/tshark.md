# tshark

## English introduction

> Packet analysis tool, CLI version of Wireshark.
> More information: <https://tshark.dev/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Monitor everything on localhost:

`tshark`

- EN (no matching Chinese example): Only capture packets matching a specific capture filter:

`tshark -f '{{udp port 53}}'`

- EN (no matching Chinese example): Only show packets matching a specific output filter:

`tshark -Y '{{http.request.method == "GET"}}'`

- EN (no matching Chinese example): Decode a TCP port using a specific protocol (e.g. HTTP):

`tshark -d tcp.port=={{8888}},{{http}}`

- EN (no matching Chinese example): Specify the format of captured output:

`tshark -T {{json|text|ps|…}}`

- EN (no matching Chinese example): Select specific fields to output:

`tshark -T {{fields|ek|json|pdml}} -e {{http.request.method}} -e {{ip.src}}`

- EN (no matching Chinese example): Write captured packet to a file:

`tshark -w {{path/to/file}}`

- EN (no matching Chinese example): Analyze packets from a file:

`tshark -r {{path/to/file.pcap}}`
