# cpufreq-aperf

## English introduction

> Calculate the average CPU frequency over a time period.
> Requires root privileges.
> More information: <https://manned.org/cpufreq-aperf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start calculating, defaulting to all CPU cores and 1 second refresh interval:

`sudo cpufreq-aperf`

- EN (no matching Chinese example): Start calculating for CPU 1 only:

`sudo cpufreq-aperf -c {{1}}`

- EN (no matching Chinese example): Start calculating with a 3 second refresh interval for all CPU cores:

`sudo cpufreq-aperf -i {{3}}`

- EN (no matching Chinese example): Calculate only once:

`sudo cpufreq-aperf -o`
