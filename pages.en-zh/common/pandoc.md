# pandoc

## English introduction

> Convert documents between various formats.
> More information: <https://pandoc.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert file to PDF (the output format is determined by file extension):

`pandoc {{input.md}} -o {{output.pdf}}`

- EN (no matching Chinese example): Force conversion to use a specific format:

`pandoc {{input.docx}} --to {{gfm}} -o {{output.md}}`

- EN (no matching Chinese example): Convert to a standalone file with the appropriate headers/footers (for LaTeX, HTML, etc.):

`pandoc {{input.md}} -s -o {{output.tex}}`

- EN (no matching Chinese example): List all supported input formats:

`pandoc --list-input-formats`

- EN (no matching Chinese example): List all supported output formats:

`pandoc --list-output-formats`
