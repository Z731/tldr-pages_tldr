# bcomps

## English introduction

> Decompose graphs into their biconnected components.
> Graphviz filters: `acyclic`, `bcomps`, `comps`, `edgepaint`, `gvcolor`, `gvpack`, `mingle`, `nop`, `sccmap`, `tred`, & `unflatten`.
> More information: <https://graphviz.org/pdf/bcomps.1.pdf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Decompose one or more graphs into their biconnected components:

`bcomps {{path/to/input1.gv}} {{path/to/input2.gv ...}} > {{path/to/output.gv}}`

- EN (no matching Chinese example): Print the number of blocks and cutvertices in one or more graphs:

`bcomps -v -s {{path/to/input1.gv}} {{path/to/input2.gv ...}}`

- EN (no matching Chinese example): Write each block and block-cutvertex tree to multiple numbered filenames based on `output.gv`:

`bcomps -x -o {{path/to/output.gv}} {{path/to/input1.gv}} {{path/to/input2.gv ...}}`

- EN (no matching Chinese example): Display help for `bcomps`:

`bcomps -?`
