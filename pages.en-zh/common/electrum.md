# electrum

## English introduction

> Ergonomic Bitcoin wallet and private key management.
> More information: <https://electrum.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new wallet:

`electrum -w {{new_wallet.dat}} create`

- EN (no matching Chinese example): Restore an existing wallet from seed offline:

`electrum -w {{recovery_wallet.dat}} restore -o`

- EN (no matching Chinese example): Create a signed transaction offline:

`electrum mktx {{recipient}} {{amount}} -f 0.0000001 -F {{from}} -o`

- EN (no matching Chinese example): Display all wallet receiving addresses:

`electrum listaddresses -a`

- EN (no matching Chinese example): Sign a message:

`electrum signmessage {{address}} {{message}}`

- EN (no matching Chinese example): Verify a message:

`electrum verifymessage {{address}} {{signature}} {{message}}`

- EN (no matching Chinese example): Connect only to a specific electrum-server instance:

`electrum -p socks5:{{127.0.0.1}}:9050 -s {{56ckl5obj37gypcu.onion}}:50001:t -1`
