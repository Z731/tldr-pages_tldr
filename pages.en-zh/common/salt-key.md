# salt-key

## English introduction

> Manages salt minion keys on the salt master.
> Needs to be run on the salt master, likely as root or with sudo.
> More information: <https://docs.saltstack.com/ref/cli/salt-key.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all accepted, unaccepted and rejected minion keys:

`salt-key -L`

- EN (no matching Chinese example): Accept a minion key by name:

`salt-key -a {{MINION_ID}}`

- EN (no matching Chinese example): Reject a minion key by name:

`salt-key -r {{MINION_ID}}`

- EN (no matching Chinese example): Print fingerprints of all public keys:

`salt-key -F`
