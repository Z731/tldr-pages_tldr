# secrethub

## English introduction

> A tool to keep secrets out of config files.
> More information: <https://secrethub.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print a secret to `stdout`:

`secrethub read {{path/to/secret}}`

- EN (no matching Chinese example): Generate a random value and store it as a new or updated secret:

`secrethub generate {{path/to/secret}}`

- EN (no matching Chinese example): Store a value from the clipboard as a new or updated secret:

`secrethub write --clip {{path/to/secret}}`

- EN (no matching Chinese example): Store a value supplied on `stdin` as a new or updated secret:

`echo "{{secret_value}}" | secrethub write {{path/to/secret}}`

- EN (no matching Chinese example): Audit a repository or secret:

`secrethub audit {{path/to/repo_or_secret}}`
