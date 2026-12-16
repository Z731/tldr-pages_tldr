# httprobe

## English introduction

> Take a list of domains and probe for working HTTP and HTTPS servers.
> More information: <https://github.com/tomnomnom/httprobe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Probe a list of domains from a text file:

`cat {{input_file}} | httprobe`

- EN (no matching Chinese example): Only check for HTTP if HTTPS is not working:

`cat {{input_file}} | httprobe --prefer-https`

- EN (no matching Chinese example): Probe additional ports with a given protocol:

`cat {{input_file}} | httprobe -p {{https:2222}}`

- EN (no matching Chinese example): Output all available options:

`httprobe --help`
