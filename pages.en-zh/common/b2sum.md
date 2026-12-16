# b2sum

## English introduction

> Calculate BLAKE2 cryptographic checksums.
> More information: <https://www.gnu.org/software/coreutils/b2sum>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Calculate the BLAKE2 checksum for a file:

`b2sum {{path/to/file}}`

- EN (no matching Chinese example): Calculate BLAKE2 checksums for multiple files:

`b2sum {{path/to/file1}} {{path/to/file2}}`

- EN (no matching Chinese example): Calculate the BLAKE2 checksum from `stdin`:

`{{some_command}} | b2sum`

- EN (no matching Chinese example): Read a file of BLAKE2 sums and filenames and verify all files have matching checksums:

`b2sum --check {{path/to/file.b2}}`

- EN (no matching Chinese example): Only show a message for missing files or when verification fails:

`b2sum --check --quiet {{path/to/file.b2}}`

- EN (no matching Chinese example): Only show a message for files for which verification fails, ignoring missing files:

`b2sum --ignore-missing --check --quiet {{path/to/file.b2}}`
