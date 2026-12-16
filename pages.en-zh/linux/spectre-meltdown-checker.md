# spectre-meltdown-checker

## English introduction

> Spectre and Meltdown mitigation detection tool.
> More information: <https://manned.org/spectre-meltdown-checker>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the currently running kernel for Spectre or Meltdown:

`sudo spectre-meltdown-checker`

- EN (no matching Chinese example): Check the currently running kernel and show an explanation of the actions to take to mitigate a vulnerability:

`sudo spectre-meltdown-checker --explain`

- EN (no matching Chinese example): Check for specific variants (defaults to all):

`sudo spectre-meltdown-checker --variant {{1|2|3|3a|4|l1tf|msbds|mfbds|mlpds|mdsum|taa|mcespc|srbds}}`

- EN (no matching Chinese example): Display output using a specific output format:

`sudo spectre-meltdown-checker --batch {{text|json|nrpe|prometheus|short}}`

- EN (no matching Chinese example): Don't use the `/sys` interface even if present:

`sudo spectre-meltdown-checker --no-sysfs`

- EN (no matching Chinese example): Check a non-running kernel:

`sudo spectre-meltdown-checker --kernel {{path/to/kernel_file}}`
