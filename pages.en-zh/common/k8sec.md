# k8sec

## English introduction

> Command-line interface tool to manage Kubernetes secrets.
> More information: <https://github.com/dtan4/k8sec>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all secrets:

`k8sec list`

- EN (no matching Chinese example): List a specific secret as a base64-encoded string:

`k8sec list {{secret_name}} --base64`

- EN (no matching Chinese example): Set a secret's value:

`k8sec set {{secret_name}} {{key=value}}`

- EN (no matching Chinese example): Set a base64-encoded value:

`k8sec set --base64 {{secret_name}} {{key=encoded_value}}`

- EN (no matching Chinese example): Unset a secret:

`k8sec unset {{secret_name}}`

- EN (no matching Chinese example): Load secrets from a file:

`k8sec load -f {{path/to/file}} {{secret_name}}`

- EN (no matching Chinese example): Dump secrets to a file:

`k8sec dump -f {{path/to/file}} {{secret_name}}`
