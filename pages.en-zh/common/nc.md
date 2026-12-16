# nc

## English introduction

> Netcat is a versatile utility for working with TCP or UDP data.
> More information: <https://nmap.org/ncat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Listen on a specified port and print any data received:

`nc -l {{port}}`

- EN (no matching Chinese example): Connect to a certain port:

`nc {{ip_address}} {{port}}`

- EN (no matching Chinese example): Set a timeout:

`nc -w {{timeout_in_seconds}} {{ipaddress}} {{port}}`

- EN (no matching Chinese example): Keep the server up after the client detaches:

`nc -k -l {{port}}`

- EN (no matching Chinese example): Keep the client up even after EOF:

`nc -q {{timeout}} {{ip_address}}`

- EN (no matching Chinese example): Scan the open ports of a specified host:

`nc -v -z {{ip_address}} {{port}}`

- EN (no matching Chinese example): Act as proxy and forward data from a local TCP port to the given remote host:

`nc -l {{local_port}} | nc {{hostname}} {{remote_port}}`
