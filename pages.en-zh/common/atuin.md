# atuin

## English introduction

> Store your shell history in a searchable database.
> Optionally sync your encrypted history between machines.
> More information: <https://atuin.sh/docs/overview/introduction/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install atuin into your shell:

`eval "$(atuin init {{bash|zsh|fish}})"`

- EN (no matching Chinese example): Import history from the shell default history file:

`atuin import auto`

- EN (no matching Chinese example): Search shell history for a specific command:

`atuin search {{command}}`

- EN (no matching Chinese example): Register an account on the default sync server:

`atuin register -u {{username}} -e {{email}} -p {{password}}`

- EN (no matching Chinese example): Login to the default sync server:

`atuin login -u {{username}} -p {{password}}`

- EN (no matching Chinese example): Sync history with the sync server:

`atuin sync`
