# pngcheck

## English introduction

> Print detailed information about and verify PNG, JNG, and MNG files.
> More information: <https://www.libpng.org/pub/png/apps/pngcheck.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print a summary for an image (width, height, and color depth):

`pngcheck {{image.png}}`

- EN (no matching Chinese example): Print information for an image with [c]olorized output:

`pngcheck -c {{image.png}}`

- EN (no matching Chinese example): Print [v]erbose information for an image:

`pngcheck -cvt {{image.png}}`

- EN (no matching Chinese example): Receive an image from `stdin` and display detailed information:

`cat {{path/to/image.png}} | pngcheck -cvt`

- EN (no matching Chinese example): [s]earch for PNGs within a specific file and display information about them:

`pngcheck -s {{image.png}}`

- EN (no matching Chinese example): Search for PNGs within another file and e[x]tract them:

`pngcheck -x {{image.png}}`
