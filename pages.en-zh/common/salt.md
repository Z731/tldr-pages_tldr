# salt

## English introduction

> Execute commands and assert state on remote salt minions.
> More information: <https://docs.saltstack.com/ref/cli/salt.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List connected minions:

`salt '*' test.ping`

- EN (no matching Chinese example): Execute a highstate on all connected minions:

`salt '*' state.highstate`

- EN (no matching Chinese example): Upgrade packages using the OS package manager (apt, yum, brew) on a subset of minions:

`salt '*.example.com' pkg.upgrade`

- EN (no matching Chinese example): Execute an arbitrary command on a particular minion:

`salt '{{minion_id}}' cmd.run "ls "`
