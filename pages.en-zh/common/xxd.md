# xxd

## English introduction

> Create a hexadecimal representation (hexdump) from a binary file, or vice-versa.
> More information: <https://manned.org/xxd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a hexdump from a binary file and display the output:

`xxd {{input_file}}`

- EN (no matching Chinese example): Generate a hexdump from a binary file and save it as a text file:

`xxd {{input_file}} {{output_file}}`

- EN (no matching Chinese example): Display a more compact output, replacing consecutive zeros (if any) with a star:

`xxd -a {{input_file}}`

- EN (no matching Chinese example): Display the output with 10 columns of one octet (byte) each:

`xxd -c {{10}} {{input_file}}`

- EN (no matching Chinese example): Display output only up to a length of 32 bytes:

`xxd -l {{32}} {{input_file}}`

- EN (no matching Chinese example): Display the output in plain mode, without any gaps between the columns:

`xxd -p {{input_file}}`

- EN (no matching Chinese example): Revert a plaintext hexdump back into binary, and save it as a binary file:

`xxd -r -p {{input_file}} {{output_file}}`
