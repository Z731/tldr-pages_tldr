# scontrol

## English introduction

> View information about and modify jobs.
> More information: <https://slurm.schedmd.com/scontrol.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show information for job:

`scontrol show job {{job_id}}`

- EN (no matching Chinese example): Suspend a comma-separated list of running jobs:

`scontrol suspend {{job_id}}`

- EN (no matching Chinese example): Resume a comma-separated list of suspended jobs:

`scontrol resume {{job_id}}`

- EN (no matching Chinese example): Hold a comma-separated list of queued jobs (Use `release` command to permit the jobs to be scheduled):

`scontrol hold {{job_id}}`

- EN (no matching Chinese example): Release a comma-separated list of suspended job:

`scontrol release {{job_id}}`
