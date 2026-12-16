# salt-call

## English introduction

> Invoke salt locally on a salt minion.
> More information: <https://docs.saltstack.com/ref/cli/salt-call.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Perform a highstate on this minion:

`salt-call state.highstate`

- EN (no matching Chinese example): Perform a highstate dry-run, compute all changes but don't actually perform them:

`salt-call state.highstate test=true`

- EN (no matching Chinese example): Perform a highstate with verbose debugging output:

`salt-call -l debug state.highstate`

- EN (no matching Chinese example): List this minion's grains:

`salt-call grains.items`
