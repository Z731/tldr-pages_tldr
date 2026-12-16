# mutool

## English introduction

> Convert PDF files, query information and extract data.
> More information: <https://mupdf.com/docs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert pages 1-10 into 10 PNGs:

`mutool convert -o {{image%d.png}} {{file.pdf}} {{1-10}}`

- EN (no matching Chinese example): Convert pages 2, 3 and 5 of a PDF into text in the standard output:

`mutool draw -F {{txt}} {{file.pdf}} {{2,3,5}}`

- EN (no matching Chinese example): Concatenate two PDFs:

`mutool merge -o {{output.pdf}} {{input1.pdf}} {{input2.pdf}}`

- EN (no matching Chinese example): Query information about all content embedded in a PDF:

`mutool info {{input.pdf}}`

- EN (no matching Chinese example): Extract all images, fonts and resources embedded in a PDF out into the current directory:

`mutool extract {{input.pdf}}`

- EN (no matching Chinese example): Print the outline (table of contents) of a PDF:

`mutool show {{input.pdf}} outline`
