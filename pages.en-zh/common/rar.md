# rar

## English introduction

> The RAR archiver. Supports multi-volume archives that can be optionally self-extracting.
> More information: <https://manned.org/rar>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Archive 1 or more files:

`rar a {{path/to/archive_name.rar}} {{path/to/file1}} {{path/to/file2}} {{path/to/file3}}`

- EN (no matching Chinese example): Archive a directory:

`rar a {{path/to/archive_name.rar}} {{path/to/directory}}`

- EN (no matching Chinese example): Split the archive into parts of equal size (50M):

`rar a -v{{50M}} -R {{path/to/archive_name.rar}} {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Password protect the resulting archive:

`rar a -p{{password}} {{path/to/archive_name.rar}} {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Encrypt file data and headers with password:

`rar a -hp{{password}} {{path/to/archive_name.rar}} {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Use a specific compression level (0-5):

`rar a -m{{compression_level}} {{path/to/archive_name.rar}} {{path/to/file_or_directory}}`
