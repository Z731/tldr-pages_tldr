# ctrlaltdel

## English introduction

> Utility to control what happens when CTRL+ALT+DEL is pressed.
> More information: <https://manned.org/ctrlaltdel>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get current setting:

`ctrlaltdel`

- EN (no matching Chinese example): Set CTRL+ALT+DEL to reboot immediately, without any preparation:

`sudo ctrlaltdel hard`

- EN (no matching Chinese example): Set CTRL+ALT+DEL to reboot "normally", giving processes a chance to exit first (send SIGINT to PID1):

`sudo ctrlaltdel soft`
