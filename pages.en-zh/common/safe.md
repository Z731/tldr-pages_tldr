# safe

## English introduction

> A CLI to interact with HashiCorp Vault.
> More information: <https://github.com/starkandwayne/safe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a safe target:

`safe target {{vault_addr}} {{target_name}}`

- EN (no matching Chinese example): Authenticate the CLI client against the Vault server, using an authentication token:

`safe auth {{authentication_token}}`

- EN (no matching Chinese example): Print the environment variables describing the current target:

`safe env`

- EN (no matching Chinese example): Display a tree hierarchy of all reachable keys for a given path:

`safe tree {{path}}`

- EN (no matching Chinese example): Move a secret from one path to another:

`safe move {{old/path/to/secret}} {{new/path/to/secret}}`

- EN (no matching Chinese example): Generate a new 2048-bit SSH key-pair and store it:

`safe ssh {{2048}} {{path/to/secret}}`

- EN (no matching Chinese example): Set non-sensitive keys for a secret:

`safe set {{path/to/secret}} {{key}}={{value}}`

- EN (no matching Chinese example): Set auto-generated password in a secret:

`safe gen {{path/to/secret}} {{key}}`
