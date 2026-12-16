# guacd

## English introduction

> Apache Guacamole proxy daemon.
> Support loader for client plugins to interface between the Guacamole protocol and any arbitrary remote desktop protocol (e.g. RDP, VNC, Other).
> More information: <https://guacamole.apache.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Bind to a specific port on localhost:

`guacd -b {{127.0.0.1}} -l {{4823}}`

- EN (no matching Chinese example): Start in debug mode, keeping the process in the foreground:

`guacd -f -L {{debug}}`

- EN (no matching Chinese example): Start with TLS support:

`guacd -C {{my-cert.crt}} -K {{my-key.pem}}`

- EN (no matching Chinese example): Write the PID to a file:

`guacd -p {{path/to/file.pid}}`
