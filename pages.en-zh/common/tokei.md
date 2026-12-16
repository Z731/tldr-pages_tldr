# tokei

## English introduction

> A program that prints out statistics about code.
> More information: <https://github.com/XAMPPRocky/tokei>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get a report on the code in a directory and all subdirectories:

`tokei {{path/to/directory}}`

- EN (no matching Chinese example): Get a report for a directory excluding `.min.js` files:

`tokei {{path/to/directory}} -e {{*.min.js}}`

- EN (no matching Chinese example): Print out statistics for individual files in a directory:

`tokei {{path/to/directory}} --files`

- EN (no matching Chinese example): Get a report for all files of type Rust and Markdown:

`tokei {{path/to/directory}} -t={{Rust}},{{Markdown}}`
