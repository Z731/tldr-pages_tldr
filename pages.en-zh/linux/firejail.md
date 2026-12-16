# firejail

## English introduction

> Securely sandboxes processes to containers using built-in Linux capabilities.
> More information: <https://manned.org/firejail>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Integrate firejail with your desktop environment:

`sudo firecfg`

- EN (no matching Chinese example): Open a restricted Mozilla Firefox:

`firejail {{firefox}}`

- EN (no matching Chinese example): Start a restricted Apache server on a known interface and address:

`firejail --net={{eth0}} --ip={{192.168.1.244}} {{/etc/init.d/apache2}} {{start}}`

- EN (no matching Chinese example): List running sandboxes:

`firejail --list`

- EN (no matching Chinese example): List network activity from running sandboxes:

`firejail --netstats`

- EN (no matching Chinese example): Shutdown a running sandbox:

`firejail --shutdown={{7777}}`
