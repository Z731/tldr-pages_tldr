# lp

## English introduction

> Print files.
> More information: <https://manned.org/lp>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the output of a command to the default printer (see `lpstat` command):

`echo "test" | lp`

- EN (no matching Chinese example): Print a file to the default printer:

`lp {{path/to/filename}}`

- EN (no matching Chinese example): Print a file to a named printer (see `lpstat` command):

`lp -d {{printer_name}} {{path/to/filename}}`

- EN (no matching Chinese example): Print N copies of file to default printer (replace N with desired number of copies):

`lp -n {{N}} {{path/to/filename}}`

- EN (no matching Chinese example): Print only certain pages to the default printer (print pages 1, 3-5, and 16):

`lp -P 1,3-5,16 {{path/to/filename}}`

- EN (no matching Chinese example): Resume printing a job:

`lp -i {{job_id}} -H resume`
