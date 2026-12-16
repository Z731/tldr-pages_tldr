# latexmk

## English introduction

> Compile LaTeX source files into finished documents.
> Automatically does multiple runs when needed.
> More information: <https://mg.readthedocs.io/latexmk.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a DVI (Device Independent file) document from every source:

`latexmk`

- EN (no matching Chinese example): Compile a DVI document from a specific source file:

`latexmk {{source.tex}}`

- EN (no matching Chinese example): Compile a PDF document:

`latexmk -pdf {{source.tex}}`

- EN (no matching Chinese example): Force the generation of a document even if there are errors:

`latexmk -f {{source.tex}}`

- EN (no matching Chinese example): Clean up temporary TEX files created for a specific TEX file:

`latexmk -c {{source.tex}}`

- EN (no matching Chinese example): Clean up all temporary TEX files in the current directory:

`latexmk -c`
