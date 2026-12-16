# croc

## English introduction

> Send and receive files easily and securely over any network.
> More information: <https://github.com/schollz/croc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send a file or directory:

`croc send {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Send a file or directory with a specific passphrase:

`croc send --code {{passphrase}} {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Receive a file or directory on receiving machine:

`croc {{passphrase}}`

- EN (no matching Chinese example): Send and connect over a custom relay:

`croc --relay {{ip_to_relay}} send {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Receive and connect over a custom relay:

`croc --relay {{ip_to_relay}} {{passphrase}}`

- EN (no matching Chinese example): Host a croc relay on the default ports:

`croc relay`

- EN (no matching Chinese example): Display parameters and options for a croc command:

`croc {{send|relay}} --help`
