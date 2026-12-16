# unzipsfx

## English introduction

> Create a self-extracting compressed binary file by prepending self-extracting stubs on a `zip` file.
> More information: <https://manned.org/unzipsfx>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a self-extracting binary file of a `zip` archive:

`cat unzipsfx {{path/to/archive.zip}} > {{filename}} && chmod 755 {{filename}}`

- EN (no matching Chinese example): Extract a self-extracting binary in the current directory:

`{{./path/to/binary)}}`

- EN (no matching Chinese example): Test a self-extracting binary for errors:

`{{./path/to/binary)}} -t`

- EN (no matching Chinese example): Print content of a file in the self-extracting binary without extraction:

`{{./path/to/binary)}} -c {{path/to/filename}}`

- EN (no matching Chinese example): Print comments on `zip` archive in the self-extracting binary:

`{{./path/to/binary)}} -z`
