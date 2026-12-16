# gnomon

## English introduction

> Utility to annotate console logging statements with timestamps and find slow processes.
> More information: <https://github.com/paypal/gnomon>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Use UNIX (or DOS) pipes to pipe the `stdout` of any command through gnomon:

`{{npm test}} | gnomon`

- EN (no matching Chinese example): Show number of seconds since the start of the process:

`{{npm test}} | gnomon --type=elapsed-total`

- EN (no matching Chinese example): Show an absolute timestamp in UTC:

`{{npm test}} | gnomon --type=absolute`

- EN (no matching Chinese example): Set a high threshold of 0.5 seconds for the elapsed time; exceeding which the timestamp will be colored bright red:

`{{npm test}} | gnomon --high {{0.5}}`

- EN (no matching Chinese example): Set a medium threshold of 0.2 seconds (Timestamp will be colored bright yellow):

`{{npm test}} | gnomon --medium {{0.2}}`
