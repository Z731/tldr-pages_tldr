# mimetype

## English introduction

> Automatically determine the MIME type of a file.
> More information: <https://manned.org/mimetype>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the MIME type of a given file:

`mimetype {{path/to/file}}`

- EN (no matching Chinese example): Display only the MIME type, and not the filename:

`mimetype --brief {{path/to/file}}`

- EN (no matching Chinese example): Display a description of the MIME type:

`mimetype --describe {{path/to/file}}`

- EN (no matching Chinese example): Determine the MIME type of `stdin` (does not check a filename):

`{{some_command}} | mimetype --stdin`

- EN (no matching Chinese example): Display debug information about how the MIME type was determined:

`mimetype --debug {{path/to/file}}`

- EN (no matching Chinese example): Display all the possible MIME types of a given file in confidence order:

`mimetype --all {{path/to/file}}`

- EN (no matching Chinese example): Explicitly specify the 2-letter language code of the output:

`mimetype --language {{path/to/file}}`
