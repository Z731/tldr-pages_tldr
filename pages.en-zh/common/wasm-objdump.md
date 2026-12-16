# wasm-objdump

## English introduction

> Display information from WebAssembly binaries.
> More information: <https://github.com/WebAssembly/wabt>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the section headers of a given binary:

`wasm-objdump -h {{file.wasm}}`

- EN (no matching Chinese example): Display the entire disassembled output of a given binary:

`wasm-objdump -d {{file.wasm}}`

- EN (no matching Chinese example): Display the details of each section:

`wasm-objdump --details {{file.wasm}}`

- EN (no matching Chinese example): Display the details of a given section:

`wasm-objdump --section '{{import}}' --details {{file.wasm}}`
