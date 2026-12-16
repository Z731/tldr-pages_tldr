# sha256sum

## English introduction

> Calculate SHA256 cryptographic checksums.
> More information: <https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Calculate the SHA256 checksum for a file:

`sha256sum {{path/to/file}}`

- EN (no matching Chinese example): Calculate SHA256 checksums for multiple files:

`sha256sum {{path/to/file1}} {{path/to/file2}}`

- EN (no matching Chinese example): Calculate and save the list of SHA256 checksums to a file:

`sha256sum {{path/to/file1}} {{path/to/file2}} > {{path/to/file.sha256}}`

- EN (no matching Chinese example): Read a file of SHA256 sums and verify all files have matching checksums:

`sha256sum --check {{path/to/file.sha256}}`

- EN (no matching Chinese example): Only show a message for missing files or when verification fails:

`sha256sum --check --quiet {{path/to/file.sha256}}`

- EN (no matching Chinese example): Only show a message for files for which verification fails, ignoring missing files:

`sha256sum --ignore-missing --check --quiet {{path/to/file.sha256}}`
