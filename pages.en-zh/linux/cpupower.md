# cpupower

## English introduction

> Tools regarding CPU power and tuning options.
> This command is available as part of the `cpupower` package, or as part of `kernel-tools` on Fedora.
> More information: <https://manned.org/cpupower>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List CPUs:

`sudo cpupower --cpu {{all}} info`

- EN (no matching Chinese example): Print information about all cores:

`sudo cpupower --cpu {{all}} info`

- EN (no matching Chinese example): Set all CPUs to a power-saving frequency governor:

`sudo cpupower --cpu {{all}} frequency-set --governor {{powersave}}`

- EN (no matching Chinese example): Print CPU 0's available frequency [g]overnors:

`sudo cpupower --cpu {{0}} frequency-info g | grep "analyzing\|governors"`

- EN (no matching Chinese example): Print CPU 4's frequency from the hardware, in a human-readable format:

`sudo cpupower --cpu {{4}} frequency-info --hwfreq --human`
