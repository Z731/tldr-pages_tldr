# sstat

## English introduction

> View information about running jobs.
> More information: <https://slurm.schedmd.com/sstat.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display status information of a comma-separated list of jobs:

`sstat --jobs={{job_id}}`

- EN (no matching Chinese example): Display job ID, average CPU and average virtual memory size of a comma-separated list of jobs, with pipes as column delimiters:

`sstat --parsable --jobs={{job_id}} --format={{JobID}},{{AveCPU}},{{AveVMSize}}`

- EN (no matching Chinese example): Display list of fields available:

`sstat --helpformat`
