# pdftotext

## English introduction

> Convert PDF files to plain text format.
> More information: <https://www.xpdfreader.com/pdftotext-man.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert `filename.pdf` to plain text and print it to standard output:

`pdftotext {{filename.pdf}} -`

- EN (no matching Chinese example): Convert `filename.pdf` to plain text and save it as `filename.txt`:

`pdftotext {{filename.pdf}}`

- EN (no matching Chinese example): Convert `filename.pdf` to plain text and preserve the layout:

`pdftotext -layout {{filename.pdf}}`

- EN (no matching Chinese example): Convert `input.pdf` to plain text and save it as `output.txt`:

`pdftotext {{input.pdf}} {{output.txt}}`

- EN (no matching Chinese example): Convert pages 2, 3 and 4 of `input.pdf` to plain text and save them as `output.txt`:

`pdftotext -f {{2}} -l {{4}} {{input.pdf}} {{output.txt}}`
