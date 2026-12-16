# register_new_matrix_user

## English introduction

> Used to register new users with a given home server when registration has been disabled.
> More information: <https://manned.org/register_new_matrix_user>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a user interactively:

`register_new_matrix_user --config {{path/to/homeserver.yaml}}`

- EN (no matching Chinese example): Create an admin user interactively:

`register_new_matrix_user --config {{path/to/homeserver.yaml}} --admin`

- EN (no matching Chinese example): Create an admin user non-interactively (not recommended):

`register_new_matrix_user --config {{path/to/homeserver.yaml}} --user {{username}} --password {{password}} --admin`
