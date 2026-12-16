# bitcoin-cli

## English introduction

> Command-line client to interact with the Bitcoin daemon via RPC calls.
> Uses the configuration defined in `bitcoin.conf`.
> More information: <https://en.bitcoin.it/wiki/Running_Bitcoin#Command-line_arguments>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send a transaction to a given address:

`bitcoin-cli sendtoaddress "{{address}}" {{amount}}`

- EN (no matching Chinese example): Generate one or more blocks:

`bitcoin-cli generate {{num_blocks}}`

- EN (no matching Chinese example): Print high-level information about the wallet:

`bitcoin-cli getwalletinfo`

- EN (no matching Chinese example): List all outputs from previous transactions available to fund outgoing transactions:

`bitcoin-cli listunspent`

- EN (no matching Chinese example): Export the wallet information to a text file:

`bitcoin-cli dumpwallet "{{path/to/file}}"`
