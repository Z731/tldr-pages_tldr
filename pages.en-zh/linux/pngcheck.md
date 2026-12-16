# pngcheck

## English introduction

> Forensics tool for validating the integrity of PNG based (`.png`, `.jng`, `.mng`) image files.
> Can also extract embedded images and text from a file.
> More information: <https://www.libpng.org/pub/png/apps/pngcheck.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Verify the integrity of an image file:

`pngcheck {{path/to/file.png}}`

- EN (no matching Chinese example): Check the file with [v]erbose and [c]olorized output:

`pngcheck -vc {{path/to/file.png}}`

- EN (no matching Chinese example): Display contents of [t]ext chunks and [s]earch for PNGs within a specific file:

`pngcheck -ts {{path/to/file.png}}`

- EN (no matching Chinese example): Search for, and e[x]tract embedded PNGs within a specific file:

`pngcheck -x {{path/to/file.png}}`
