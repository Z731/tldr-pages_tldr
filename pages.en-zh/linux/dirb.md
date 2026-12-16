# dirb

## English introduction

> Scan HTTP-based webservers for directories and files.
> More information: <https://dirb.sourceforge.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan a webserver using the default wordlist:

`dirb {{https://example.org}}`

- EN (no matching Chinese example): Scan a webserver using a custom wordlist:

`dirb {{https://example.org}} {{path/to/wordlist.txt}}`

- EN (no matching Chinese example): Scan a webserver non-recursively:

`dirb {{https://example.org}} -r`

- EN (no matching Chinese example): Scan a webserver using a specified user-agent and cookie for HTTP-requests:

`dirb {{https://example.org}} -a {{user_agent_string}} -c {{cookie_string}}`
