# sacct

## English introduction

> Display accounting data from the Slurm service.
> More information: <https://slurm.schedmd.com/sacct.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display job id, job name, partition, account, number of allocated cpus, job state, and job exit codes for recent jobs:

`sacct`

- EN (no matching Chinese example): Display job id, job state, job exit code for recent jobs:

`sacct --brief`

- EN (no matching Chinese example): Display the allocations of a job:

`sacct --jobs {{job_id}} --allocations`

- EN (no matching Chinese example): Display elapsed time, job name, number of requested CPUs, and memory requested of a job:

`sacct --jobs {{job_id}} --format={{elapsed}},{{jobname}},{{reqcpus}},{{reqmem}}`
