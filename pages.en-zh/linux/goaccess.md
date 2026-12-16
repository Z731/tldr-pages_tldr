# goaccess

## English introduction

> An open source real-time web log analyzer.
> More information: <https://goaccess.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Analyze one or more log files in interactive mode:

`goaccess {{path/to/logfile1 path/to/file2 ...}}`

- EN (no matching Chinese example): Use a specific log-format (or pre-defined formats like "combined"):

`goaccess {{path/to/logfile}} --log-format={{format}}`

- EN (no matching Chinese example): Analyze a log from `stdin`:

`tail -f {{path/to/logfile}} | goaccess -`

- EN (no matching Chinese example): Analyze a log and write it to an HTML file in real-time:

`goaccess {{path/to/logfile}} --output {{path/to/file.html}} --real-time-html`
