# wg

## English introduction

> Manage the configuration of WireGuard interfaces.
> More information: <https://www.wireguard.com/quickstart/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check status of currently active interfaces:

`wg`

- EN (no matching Chinese example): Generate a new private key:

`wg genkey`

- EN (no matching Chinese example): Generate a public key from a private key:

`wg pubkey < {{path/to/private_key}} > {{path/to/public_key}}`

- EN (no matching Chinese example): Generate a public and private key:

`wg genkey | tee {{path/to/private_key}} | wg pubkey > {{path/to/public_key}}`

- EN (no matching Chinese example): Show the current configuration of a wireguard interface:

`wg showconf {{wg0}}`
