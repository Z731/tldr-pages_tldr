# powerstat

## English introduction

> Measures the power consumption of a computer that has a battery power source or supports the RAPL interface.
> More information: <https://manned.org/powerstat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Measure power with the default of 10 samples with an interval of 10 seconds:

`powerstat`

- EN (no matching Chinese example): Measure power with custom number of samples and interval duration:

`powerstat {{interval}} {{number_of_samples}}`

- EN (no matching Chinese example): Measure power using Intel's RAPL interface:

`powerstat -R {{interval}} {{number_of_samples}}`

- EN (no matching Chinese example): Show a histogram of the power measurements:

`powerstat -H {{interval}} {{number_of_samples}}`

- EN (no matching Chinese example): Enable all statistics gathering options:

`powerstat -a {{interval}} {{number_of_samples}}`
