# clamscan

## English introduction

> A command-line virus scanner.
> More information: <https://www.clamav.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan a file for vulnerabilities:

`clamscan {{path/to/file}}`

- EN (no matching Chinese example): Scan all files recursively in a specific directory:

`clamscan -r {{path/to/directory}}`

- EN (no matching Chinese example): Scan data from `stdin`:

`{{command}} | clamscan -`

- EN (no matching Chinese example): Specify a virus database file or directory of files:

`clamscan --database {{path/to/database_file_or_directory}}`

- EN (no matching Chinese example): Scan the current directory and output only infected files:

`clamscan --infected`

- EN (no matching Chinese example): Output the scan report to a log file:

`clamscan --log {{path/to/log_file}}`

- EN (no matching Chinese example): Move infected files to a specific directory:

`clamscan --move {{path/to/quarantine_directory}}`

- EN (no matching Chinese example): Remove infected files:

`clamscan --remove yes`
