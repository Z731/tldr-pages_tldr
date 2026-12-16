# paccache

## English introduction

> A pacman cache cleaning utility.
> More information: <https://manned.org/paccache>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Remove all but the 3 most recent package versions from the pacman cache:

`paccache -r`

- EN (no matching Chinese example): Set the number of package versions to keep:

`paccache -rk {{num_versions}}`

- EN (no matching Chinese example): Perform a dry-run and show the number of candidate packages for deletion:

`paccache -d`

- EN (no matching Chinese example): Move candidate packages to a directory instead of deleting them:

`paccache -m {{path/to/directory}}`
