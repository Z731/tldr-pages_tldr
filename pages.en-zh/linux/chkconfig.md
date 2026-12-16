# chkconfig

## English introduction

> Manage the runlevel of services on CentOS 6.
> More information: <https://manned.org/chkconfig>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List services with runlevel:

`chkconfig --list`

- EN (no matching Chinese example): Show a service's runlevel:

`chkconfig --list {{ntpd}}`

- EN (no matching Chinese example): Enable service at boot:

`chkconfig {{sshd}} on`

- EN (no matching Chinese example): Enable service at boot for runlevels 2, 3, 4, and 5:

`chkconfig --level {{2345}} {{sshd}} on`

- EN (no matching Chinese example): Disable service at boot:

`chkconfig {{ntpd}} off`

- EN (no matching Chinese example): Disable service at boot for runlevel 3:

`chkconfig --level {{3}} {{ntpd}} off`
