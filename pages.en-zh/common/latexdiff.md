# latexdiff

## English introduction

> Determine differences between two LaTeX files.
> More information: <https://ctan.org/pkg/latexdiff>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Determine changes between different versions of a LaTeX file (the resulting LaTeX file can be compiled to show differences underlined):

`latexdiff {{old.tex}} {{new.tex}} > {{diff.tex}}`

- EN (no matching Chinese example): Determine changes between different versions of a LaTeX file by highlighting differences in boldface:

`latexdiff --type=BOLD {{old.tex}} {{new.tex}} > {{diff.tex}}`

- EN (no matching Chinese example): Determine changes between different versions of a LaTeX file, and display minor changes in equations with both added and deleted graphics:

`latexdiff --math-markup=fine --graphics-markup=both {{old.tex}} {{new.tex}} > {{diff.tex}}`
