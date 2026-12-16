# rdesktop

## English introduction

> Remote Desktop Protocol client.
> It can be used to connect the remote computer using the RDP protocol.
> More information: <https://manned.org/rdesktop>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a remote computer (default port is 3389):

`rdesktop -u {{username}} -p {{password}} {{host:port}}`

- EN (no matching Chinese example): Simple Examples:

`rdesktop -u Administrator -p passwd123 192.168.1.111:3389`

- EN (no matching Chinese example): Connect to a remote computer with full screen (press `Ctrl + Alt + Enter` to exist):

`rdesktop -u {{username}} -p {{password}} -f {{host:port}}`

- EN (no matching Chinese example): Use the customed resolution (use the letter 'x' between the number):

`rdesktop -u {{username}} -p {{password}} -g 1366x768 {{host:port}}`

- EN (no matching Chinese example): Connect to a remote computer using domain user:

`rdesktop -u {{username}} -p {{password}} -d {{domainname}} {{host:port}}`

- EN (no matching Chinese example): Use the 16-bit color (speed up):

`rdesktop -u {{username}} -p {{password}} -a 16 {{host:port}}`
