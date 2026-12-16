# kcadm.sh

## English introduction

> Perform administration tasks from the command-line interface (CLI).
> More information: <https://www.keycloak.org/docs/latest/server_admin/#admin-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an authenticated session:

`kcadm.sh config credentials --server {{host}} --realm {{realm_name}} --user {{username}} --password {{password}}`

- EN (no matching Chinese example): Create a user:

`kcadm.sh create users -s username={{username}} -r {{realm_name}}`

- EN (no matching Chinese example): List all realms:

`kcadm.sh get realms`

- EN (no matching Chinese example): Update a realm with JSON config:

`kcadm.sh update realms/{{realm_name}} -f {{path/to/file.json}}`
