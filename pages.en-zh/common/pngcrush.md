# pngcrush

## English introduction

> PNG compression utility.
> More information: <https://pmt.sourceforge.io/pngcrush>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a PNG file:

`pngcrush {{in.png}} {{out.png}}`

- EN (no matching Chinese example): Compress all PNGs and output them to the specified directory:

`pngcrush -d {{path/to/output}} *.png`

- EN (no matching Chinese example): Compress PNG file with all 114 available algorithms and pick the best result:

`pngcrush -rem allb -brute -reduce {{in.png}} {{out.png}}`
