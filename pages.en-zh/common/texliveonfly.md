# texliveonfly

## English introduction

> Downloads missing TeX Live packages while compiling `.tex` files.
> More information: <https://ctan.org/pkg/texliveonfly>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download missing packages while compiling:

`texliveonfly {{source.tex}}`

- EN (no matching Chinese example): Use a specific compiler (defaults to `pdflatex`):

`texliveonfly --compiler={{compiler}} {{source.tex}}`

- EN (no matching Chinese example): Use a custom TeX Live `bin` folder:

`texliveonfly --texlive_bin={{path/to/texlive_bin}} {{source.tex}}`
