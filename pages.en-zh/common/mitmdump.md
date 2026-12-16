# mitmdump

## English introduction

> View, record, and programmatically transform HTTP traffic.
> The command-line counterpart to mitmproxy.
> More information: <https://docs.mitmproxy.org/stable/overview-tools/#mitmdump>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a proxy and save all output to a file:

`mitmdump -w {{path/to/file}}`

- EN (no matching Chinese example): Filter a saved traffic file to just POST requests:

`mitmdump -nr {{input_filename}} -w {{output_filename}} "{{~m post}}"`

- EN (no matching Chinese example): Replay a saved traffic file:

`mitmdump -nc {{path/to/file}}`
