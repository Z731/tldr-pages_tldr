# cpufreq-info

## English introduction

> A tool to show CPU frequency information.
> More information: <https://manned.org/cpufreq-info>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show CPU frequency information for all CPUs:

`cpufreq-info`

- EN (no matching Chinese example): Show CPU frequency information for the specified CPU:

`cpufreq-info -c {{cpu_number}}`

- EN (no matching Chinese example): Show the allowed minimum and maximum CPU frequency:

`cpufreq-info -l`

- EN (no matching Chinese example): Show the current minimum and maximum CPU frequency and policy in table format:

`cpufreq-info -o`

- EN (no matching Chinese example): Show available CPU frequency policies:

`cpufreq-info -g`

- EN (no matching Chinese example): Show current CPU work frequency in a human-readable format, according to the cpufreq kernel module:

`cpufreq-info -f -m`

- EN (no matching Chinese example): Show current CPU work frequency in a human-readable format, by reading it from hardware (only available to root):

`sudo cpufreq-info -w -m`
