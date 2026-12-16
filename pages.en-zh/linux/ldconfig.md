# ldconfig

## English introduction

> Configure symlinks and cache for shared library dependencies.
> More information: <https://manned.org/ldconfig>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update symlinks and rebuild the cache (usually run when a new library is installed):

`sudo ldconfig`

- EN (no matching Chinese example): Update the symlinks for a given directory:

`sudo ldconfig -n {{path/to/directory}}`

- EN (no matching Chinese example): Print the libraries in the cache and check whether a given library is present:

`ldconfig -p | grep {{library_name}}`
