# kate

## English introduction

> KDE's advanced text editor.
> More information: <https://kate-editor.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open specific files:

`kate {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Open specific remote files:

`kate {{https://example.com/path/to/file1 https://example.com/path/to/file2 ...}}`

- EN (no matching Chinese example): Create a new editor instance even if one is already open:

`kate --new`

- EN (no matching Chinese example): Open a file with the cursor at the specific line:

`kate --line {{line_number}} {{path/to/file}}`

- EN (no matching Chinese example): Open a file with the cursor at the specific line and column:

`kate --line {{line_number}} --column {{column_number}} {{path/to/file}}`

- EN (no matching Chinese example): Create a file from `stdin`:

`cat {{path/to/file}} | kate --stdin`

- EN (no matching Chinese example): Display help:

`kate --help`
