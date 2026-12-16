# sntpd

## English introduction

> An SNTP server.
> It should not be invoked manually.
> More information: <https://linux.die.net/man/8/snmpd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start the daemon:

`sntpd`

- EN (no matching Chinese example): Overwrite existing state with the local clock (stratum 1), for running a master/primary server, without synchronizing with another (higher stratum) server:

`sntpd -L`

- EN (no matching Chinese example): Use a custom file for the SNTP state:

`sntpd -z {{path/to/state.bin}}`
