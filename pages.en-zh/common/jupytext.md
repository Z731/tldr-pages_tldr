# jupytext

## English introduction

> Tool to convert Jupyter notebooks to plain text documents, and back again.
> More information: <https://jupytext.readthedocs.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Turn a notebook into a paired `.ipynb`/`.py` notebook:

`jupytext --set-formats ipynb,py {{notebook.ipynb}}`

- EN (no matching Chinese example): Convert a notebook to a `.py` file:

`jupytext --to py {{notebook.ipynb}}`

- EN (no matching Chinese example): Convert a `.py` file to a notebook with no outputs:

`jupytext --to notebook {{notebook.py}}`

- EN (no matching Chinese example): Convert a `.md` file to a notebook and run it:

`jupytext --to notebook --execute {{notebook.md}}`

- EN (no matching Chinese example): Update the input cells in a notebook and preserve outputs and metadata:

`jupytext --update --to notebook {{notebook.py}}`

- EN (no matching Chinese example): Update all paired representations of a notebook:

`jupytext --sync {{notebook.ipynb}}`
