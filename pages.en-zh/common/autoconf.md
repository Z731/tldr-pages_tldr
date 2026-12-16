# autoconf

## English introduction

> Generate configuration scripts to automatically configure software source code packages.
> More information: <https://www.gnu.org/software/autoconf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a configuration script from `configure.ac` (if present) or `configure.in` and save this script to `configure`:

`autoconf`

- EN (no matching Chinese example): Generate a configuration script from the specified template; output to `stdout`:

`autoconf {{template-file}}`

- EN (no matching Chinese example): Generate a configuration script from the specified template (even if the input file has not changed) and write the output to a file:

`autoconf --force --output={{outfile}} {{template-file}}`
