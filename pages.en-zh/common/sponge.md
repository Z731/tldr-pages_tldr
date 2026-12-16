# sponge

## English introduction

> Soak up the input before writing the output file.
> More information: <https://manned.org/sponge>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Append file content to the source file:

`cat {{path/to/file}} | sponge -a {{path/to/file}}`

- EN (no matching Chinese example): Remove all lines starting with # in a file:

`grep -v '^{{#}}' {{path/to/file}} | sponge {{path/to/file}}`
