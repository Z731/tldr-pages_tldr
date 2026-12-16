# vault

## English introduction

> A CLI to interact with HashiCorp Vault.
> More information: <https://www.vaultproject.io/docs/commands>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a Vault server and initialize a new encrypted data store:

`vault init`

- EN (no matching Chinese example): Unseal (unlock) the vault, by providing one of the key shares needed to access the encrypted data store:

`vault unseal {{key-share-x}}`

- EN (no matching Chinese example): Authenticate the CLI client against the Vault server, using an authentication token:

`vault auth {{authentication_token}}`

- EN (no matching Chinese example): Store a new secret in the vault, using the generic back-end called "secret":

`vault write secret/{{hello}} value={{world}}`

- EN (no matching Chinese example): Read a value from the vault, using the generic back-end called "secret":

`vault read secret/{{hello}}`

- EN (no matching Chinese example): Read a specific field from the value:

`vault read -field={{field_name}} secret/{{hello}}`

- EN (no matching Chinese example): Seal (lock) the Vault server, by removing the encryption key of the data store from memory:

`vault seal`
