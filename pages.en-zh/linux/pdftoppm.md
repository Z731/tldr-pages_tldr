# pdftoppm

## English introduction

> Convert PDF document pages to portable Pixmap (image formats).
> More information: <https://manned.org/pdftoppm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Specify the range of pages to convert (N-first page, M-last page):

`pdftoppm -f 1 -l 1 input.pdf page`

- EN (no matching Chinese example): Convert only the first page of a PDF:

`pdftoppm -singlefile input.pdf page`

- EN (no matching Chinese example): Generate a monochrome PBM file (instead of a color PPM file):

`pdftoppm -mono input.pdf page`

- EN (no matching Chinese example): Generate a grayscale PGM file (instead of a color PPM file):

`pdftoppm -gray input.pdf page`

- EN (no matching Chinese example): Generate a PNG file instead a PPM file:

`pdftoppm -png input.pdf page`
