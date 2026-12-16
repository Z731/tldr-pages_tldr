# pmap

## English introduction

> Report memory map of a process or processes.
> More information: <https://manned.org/pmap>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print memory map for a specific process id (PID):

`pmap {{pid}}`

- EN (no matching Chinese example): Show the extended format:

`pmap --extended {{pid}}`

- EN (no matching Chinese example): Show the device format:

`pmap --device {{pid}}`

- EN (no matching Chinese example): Limit results to a memory address range specified by `low` and `high`:

`pmap --range {{low}},{{high}}`

- EN (no matching Chinese example): Print memory maps for multiple processes:

`pmap {{pid1 pid2 ...}}`
