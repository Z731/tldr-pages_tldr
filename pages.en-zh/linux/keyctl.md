# keyctl

## English introduction

> Manipulate the Linux kernel keyring.
> More information: <https://manned.org/keyctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List keys in a specific keyring:

`keyctl list {{target_keyring}}`

- EN (no matching Chinese example): List current keys in the user default session:

`keyctl list {{@us}}`

- EN (no matching Chinese example): Store a key in a specific keyring:

`keyctl add {{type_keyring}} {{key_name}} {{key_value}} {{target_keyring}}`

- EN (no matching Chinese example): Store a key with its value from standard input:

`echo -n {{key_value}} | keyctl padd {{type_keyring}} {{key_name}} {{target_keyring}}`

- EN (no matching Chinese example): Put a timeout on a key:

`keyctl timeout {{key_name}} {{timeout_in_seconds}}`

- EN (no matching Chinese example): Read a key and format it as a hex-dump if not printable:

`keyctl read {{key_name}}`

- EN (no matching Chinese example): Read a key and format as-is:

`keyctl pipe {{key_name}}`

- EN (no matching Chinese example): Revoke a key and prevent any further action on it:

`keyctl revoke {{key_name}}`
