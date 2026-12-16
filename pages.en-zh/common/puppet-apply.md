# puppet apply

## English introduction

> Apply Puppet manifests locally.
> More information: <https://puppet.com/docs/puppet/7/man/apply.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Apply a manifest:

`puppet apply {{path/to/manifest}}`

- EN (no matching Chinese example): Execute puppet code:

`puppet apply --execute {{code}}`

- EN (no matching Chinese example): Use a specific module and hiera config file:

`puppet apply --modulepath {{path/to/directory}} --hiera_config {{path/to/file}} {{path/to/manifest}}`
