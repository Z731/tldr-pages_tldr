# socat

## English introduction

> Multipurpose relay (SOcket CAT).
> More information: <https://www.dest-unreach.org/socat/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Listen to a port, wait for an incoming connection and transfer data to STDIO:

`socat - TCP-LISTEN:8080,fork`

- EN (no matching Chinese example): Create a connection to a host and port, transfer data in STDIO to connected host:

`socat - TCP4:www.example.com:80`

- EN (no matching Chinese example): Forward incoming data of a local port to another host and port:

`socat TCP-LISTEN:80,fork TCP4:www.example.com:80`
