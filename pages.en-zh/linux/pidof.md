# pidof

## English introduction

> Gets the ID of a process using its name.
> More information: <https://manned.org/pidof>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all process IDs with given name:

`pidof {{bash}}`

- EN (no matching Chinese example): List a single process ID with given name:

`pidof -s {{bash}}`

- EN (no matching Chinese example): List process IDs including scripts with given name:

`pidof -x {{script.py}}`

- EN (no matching Chinese example): Kill all processes with given name:

`kill $(pidof {{name}})`
