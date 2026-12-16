# clamdscan

## English introduction

> A command-line virus scanner using the ClamAV Daemon.
> More information: <https://www.clamav.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan a file or directory for vulnerabilities:

`clamdscan {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Scan data from `stdin`:

`{{command}} | clamdscan -`

- EN (no matching Chinese example): Scan the current directory and output only infected files:

`clamdscan --infected`

- EN (no matching Chinese example): Output the scan report to a log file:

`clamdscan --log {{path/to/log_file}}`

- EN (no matching Chinese example): Move infected files to a specific directory:

`clamdscan --move {{path/to/quarantine_directory}}`

- EN (no matching Chinese example): Remove infected files:

`clamdscan --remove`

- EN (no matching Chinese example): Use multiple threads to scan a directory:

`clamdscan --multiscan`

- EN (no matching Chinese example): Pass the file descriptor instead of streaming the file to the daemon:

`clamdscan --fdpass`
