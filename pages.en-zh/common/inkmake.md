# inkmake

## English introduction

> GNU Makefile-style SVG exporting using Inkscape's backend.
> More information: <https://github.com/wader/inkmake>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Export an SVG file executing the specified Inkfile:

`inkmake {{path/to/Inkfile}}`

- EN (no matching Chinese example): Execute an Inkfile and show detailed information:

`inkmake --verbose {{path/to/Inkfile}}`

- EN (no matching Chinese example): Execute an Inkfile, specifying SVG input file(s) and an output file:

`inkmake --svg {{path/to/file.svg}} --out {{path/to/output_image}} {{path/to/Inkfile}}`

- EN (no matching Chinese example): Specify a custom Inkscape binary to use as the backend:

`inkmake --inkscape {{/Applications/Inkscape.app/Contents/Resources/bin/inkscape}} {{path/to/Inkfile}}`

- EN (no matching Chinese example): Display help:

`inkmake --help`
