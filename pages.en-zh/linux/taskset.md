# taskset

## English introduction

> Get or set a process' CPU affinity or start a new process with a defined CPU affinity.
> More information: <https://manned.org/taskset>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get a running process' CPU affinity by PID:

`taskset --pid --cpu-list {{pid}}`

- EN (no matching Chinese example): Set a running process' CPU affinity by PID:

`taskset --pid --cpu-list {{cpu_id}} {{pid}}`

- EN (no matching Chinese example): Start a new process with affinity for a single CPU:

`taskset --cpu-list {{cpu_id}} {{command}}`

- EN (no matching Chinese example): Start a new process with affinity for multiple non-sequential CPUs:

`taskset --cpu-list {{cpu_id_1}},{{cpu_id_2}},{{cpu_id_3}}`

- EN (no matching Chinese example): Start a new process with affinity for CPUs 1 through 4:

`taskset --cpu-list {{cpu_id_1}}-{{cpu_id_4}}`
