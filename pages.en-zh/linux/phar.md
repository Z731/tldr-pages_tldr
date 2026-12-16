# phar

## English introduction

> Create, update or extract PHP archives (PHAR).
> More information: <https://manned.org/phar>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add space-separated files or directories to a Phar file:

`phar add -f {{path/to/phar_file}} {{files_or_directories}}`

- EN (no matching Chinese example): Display the contents of a Phar file:

`phar list -f {{path/to/phar_file}}`

- EN (no matching Chinese example): Delete the specified file or directory from a Phar file:

`phar delete -f {{path/to/phar_file}} -e {{file_or_directory}}`

- EN (no matching Chinese example): Display full usage information and available hashing/compression algorithms:

`phar help`

- EN (no matching Chinese example): Compress or uncompress files and directories in a Phar file:

`phar compress -f {{path/to/phar_file}} -c {{algorithm}}`

- EN (no matching Chinese example): Get information about a Phar file:

`phar info -f {{path/to/phar_file}}`

- EN (no matching Chinese example): Sign a Phar file with a specific hash algorithm:

`phar sign -f {{path/to/phar_file}} -h {{algorithm}}`

- EN (no matching Chinese example): Sign a Phar file with an OpenSSL private key:

`phar sign -f {{path/to/phar_file}} -h openssl -y {{path/to/private_key}}`
