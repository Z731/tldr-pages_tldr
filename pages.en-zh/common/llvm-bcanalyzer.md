# llvm-bcanalyzer

## English introduction

> LLVM Bitcode (`.bc`) analyzer.
> More information: <https://llvm.org/docs/CommandGuide/llvm-bcanalyzer.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print statistics about a Bitcode file:

`llvm-bcanalyzer {{path/to/file.bc}}`

- EN (no matching Chinese example): Print an SGML representation and statistics about a Bitcode file:

`llvm-bcanalyzer -dump {{path/to/file.bc}}`

- EN (no matching Chinese example): Read a Bitcode file from `stdin` and analyze it:

`cat {{path/to/file.bc}} | llvm-bcanalyzer`
