# gdebi

## English introduction

> Simple tool to install `.deb` files.
> More information: <https://www.commandlinux.com/man-page/man1/gdebi.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install local `.deb` packages resolving and installing its dependencies:

`gdebi {{path/to/package.deb}}`

- EN (no matching Chinese example): Display the program version:

`gdebi --version`

- EN (no matching Chinese example): Do not show progress information:

`gdebi {{path/to/package.deb}} --quiet`

- EN (no matching Chinese example): Set an APT configuration option:

`gdebi {{path/to/package.deb}} --option={{APT_OPTS}}`

- EN (no matching Chinese example): Use alternative root dir:

`gdebi {{path/to/package.deb}} --root={{path/to/root_dir}}`
