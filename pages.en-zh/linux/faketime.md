# faketime

## English introduction

> Fake the system time for a given command.
> More information: <https://manned.org/faketime>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Fake the time to this evening, before printing the result of `date`:

`faketime '{{today 23:30}}' {{date}}`

- EN (no matching Chinese example): Open a new `bash` shell, which uses yesterday as the current date:

`faketime '{{yesterday}}' {{bash}}`

- EN (no matching Chinese example): Simulate how a program would act next Friday night:

`faketime '{{next Friday 1 am}}' {{path/to/program}}`
