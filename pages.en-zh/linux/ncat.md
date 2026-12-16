# ncat

## English introduction

> Use the normal `cat` functionality over networks.
> More information: <https://manned.org/ncat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Listen for input on the specified port and write it to the specified file:

`ncat -l {{port}} > {{path/to/file}}`

- EN (no matching Chinese example): Accept multiple connections and keep ncat open after they have been closed:

`ncat -lk {{port}}`

- EN (no matching Chinese example): Write output of specified file to the specified host on the specified port:

`ncat {{address}} {{port}} < {{path/to/file}}`
