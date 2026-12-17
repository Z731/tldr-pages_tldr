# pdffonts

## English introduction

> Portable Document Format (PDF) file fonts information viewer.
> More information: <https://www.xpdfreader.com/pdffonts-man.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print PDF file fonts information:

`pdffonts input.pdf`

- EN (no matching Chinese example): Specify user password for PDF file to bypass security restrictions:

`pdffonts -upw example-password input.pdf`

- EN (no matching Chinese example): Specify owner password for PDF file to bypass security restrictions:

`pdffonts -opw example-password input.pdf`

- EN (no matching Chinese example): Print additional information on location of the font that will be used when the PDF file is rasterized:

`pdffonts -loc {{path/to/file.pdf}}`

- EN (no matching Chinese example): Print additional information on location of the font that will be used when the PDF file is converted to PostScript:

`pdffonts -locPS {{path/to/file.pdf}}`
