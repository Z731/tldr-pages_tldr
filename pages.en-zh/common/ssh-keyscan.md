# ssh-keyscan

## English introduction

> Get the public ssh keys of remote hosts.
> More information: <https://man.openbsd.org/ssh-keyscan>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Retrieve all public ssh keys of a remote host:

`ssh-keyscan {{host}}`

- EN (no matching Chinese example): Retrieve all public ssh keys of a remote host listening on a specific port:

`ssh-keyscan -p {{port}} {{host}}`

- EN (no matching Chinese example): Retrieve certain types of public ssh keys of a remote host:

`ssh-keyscan -t {{rsa,dsa,ecdsa,ed25519}} {{host}}`

- EN (no matching Chinese example): Manually update the ssh known_hosts file with the fingerprint of a given host:

`ssh-keyscan -H {{host}} >> ~/.ssh/known_hosts`
