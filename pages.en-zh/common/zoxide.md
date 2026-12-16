# zoxide

## English introduction

> Keep track of the most frequently used directories.
> Uses a ranking algorithm to navigate to the best match.
> More information: <https://github.com/ajeetdsouza/zoxide>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Go to the highest-ranked directory that contains "foo" in the name:

`zoxide query {{foo}}`

- EN (no matching Chinese example): Go to the highest-ranked directory that contains "foo" and then "bar":

`zoxide query {{foo}} {{bar}}`

- EN (no matching Chinese example): Start an interactive directory search (requires `fzf`):

`zoxide query --interactive`

- EN (no matching Chinese example): Add a directory or increment its rank:

`zoxide add {{path/to/directory}}`

- EN (no matching Chinese example): Remove a directory from `zoxide`'s database interactively:

`zoxide remove {{path/to/directory}} --interactive`

- EN (no matching Chinese example): Generate shell configuration for command aliases (`z`, `za`, `zi`, `zq`, `zr`):

`zoxide init {{bash|fish|zsh}}`
