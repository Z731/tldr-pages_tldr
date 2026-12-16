# pixterm

## English introduction

> Image printing in the terminal.
> See also: `chafa`, `catimg`.
> More information: <https://github.com/eliukblau/pixterm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Render a static image directly in the terminal:

`pixterm {{path/to/file}}`

- EN (no matching Chinese example): Use the image's original aspect ratio:

`pixterm -s 2 {{path/to/file}}`

- EN (no matching Chinese example): Specify a custom aspect ratio using a specific number of [t]erminal [r]ows and [c]olumns:

`pixterm -tr {{24}} -tc {{80}} {{path/to/file}}`

- EN (no matching Chinese example): Filter the output with a [m]atte background color and character [d]ithering:

`pixterm -m {{000000}} -d 2 {{path/to/file}}`
