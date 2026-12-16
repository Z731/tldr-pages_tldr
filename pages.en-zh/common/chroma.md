# chroma

## English introduction

> Chroma is a general-purpose syntax highlighting library and corresponding command, for Go.
> More information: <https://github.com/alecthomas/chroma>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Highlight a source file with python lexer and output to terminal:

`chroma --lexer="{{python}}" {{source_file}}`

- EN (no matching Chinese example): Highlight a source file with the Go lexer and output to an HTML file:

`chroma --lexer="{{go}}" --formatter="{{html}}" {{source_file}} > {{html_file}}`

- EN (no matching Chinese example): Highlight a source file with the C++ lexer and output to an SVG, using the Monokai style:

`chroma --lexer="{{c++}}" --formatter="{{svg}}" --syle="{{monokai}}" {{source_file}} > {{svg_file}}`
