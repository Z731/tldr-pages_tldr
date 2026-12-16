# mingle

## English introduction

> Bundle the edges of a graph layout.
> Graphviz filters: `acyclic`, `bcomps`, `comps`, `edgepaint`, `gvcolor`, `gvpack`, `mingle`, `nop`, `sccmap`, `tred`, & `unflatten`.
> More information: <https://www.graphviz.org/pdf/mingle.1.pdf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Bundle the edges of one or more graph layouts (that already have layout information):

`mingle {{path/to/layout1.gv}} {{path/to/layout2.gv ...}} > {{path/to/output.gv}}`

- EN (no matching Chinese example): Perform layout, bundling, and output to a picture with one command:

`dot {{path/to/input.gv}} | mingle | dot -T {{png}} > {{path/to/output.png}}`

- EN (no matching Chinese example): Display help for `mingle`:

`mingle -?`
