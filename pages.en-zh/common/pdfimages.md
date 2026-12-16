# pdfimages

## English introduction

> Utility for extracting images from PDFs.
> More information: <https://manned.org/pdfimages>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Extract all images from a PDF file and save them as PNGs:

`pdfimages -png {{path/to/file.pdf}} {{filename_prefix}}`

- EN (no matching Chinese example): Extract images from pages 3 to 5:

`pdfimages -f {{3}} -l {{5}} {{path/to/file.pdf}} {{filename_prefix}}`

- EN (no matching Chinese example): Extract images from a PDF file and include the page number in the output filenames:

`pdfimages -p {{path/to/file.pdf}} {{filename_prefix}}`

- EN (no matching Chinese example): List information about all the images in a PDF file:

`pdfimages -list {{path/to/file.pdf}}`
