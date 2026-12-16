# transfersh

## English introduction

> An unofficial command-line client for transfer.sh.
> More information: <https://github.com/AlpixTM/transfersh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Upload a file to transfer.sh:

`transfersh {{path/to/file}}`

- EN (no matching Chinese example): Upload a file showing a progress bar (requires Python package `requests_toolbelt`):

`transfersh --progress {{path/to/file}}`

- EN (no matching Chinese example): Upload a file using a different file name:

`transfersh --name {{filename}} {{path/to/file}}`

- EN (no matching Chinese example): Upload a file to a custom transfer.sh server:

`transfersh --servername {{upload.server.name}} {{path/to/file}}`

- EN (no matching Chinese example): Upload all files from a directory recursively:

`transfersh --recursive {{path/to/directory/}}`

- EN (no matching Chinese example): Upload a specific directory as an uncompressed tar:

`transfersh -rt {{path/to/directory}}`
