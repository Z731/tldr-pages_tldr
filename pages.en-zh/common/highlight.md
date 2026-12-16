# highlight

## English introduction

> Outputs syntax-highlighted source code to a variety of formats.
> More information: <https://www.andre-simon.de/doku/highlight/highlight.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Produce a complete HTML document from a source code file:

`highlight --out-format={{html}} --style {{theme_name}} --syntax {{language}} {{path/to/source_code}}`

- EN (no matching Chinese example): Produce an HTML fragment, suitable for inclusion in a larger document:

`highlight --out-format={{html}} --fragment --syntax {{language}} {{source_file}}`

- EN (no matching Chinese example): Inline the CSS styling in every tag:

`highlight --out-format={{html}} --inline-css --syntax {{language}} {{source_file}}`

- EN (no matching Chinese example): List all supported languages, themes, or plugins:

`highlight --list-scripts {{langs|themes|plugins}}`

- EN (no matching Chinese example): Print a CSS stylesheet for a theme:

`highlight --out-format={{html}} --print-style --style {{theme_name}} --syntax {{language}}] --stdout`
