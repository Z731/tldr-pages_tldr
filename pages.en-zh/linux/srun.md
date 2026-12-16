# srun

## English introduction

> Create an interactive slurm job or connect to an existing job.
> More information: <https://slurm.schedmd.com/srun.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Submit a basic interactive job:

`srun --pty /bin/bash`

- EN (no matching Chinese example): Submit an interactive job with different attributes:

`srun --ntasks-per-node={{num_cores}} --mem-per-cpu={{memory_MB}} --pty /bin/bash`

- EN (no matching Chinese example): Connect to a worker node with a job running:

`srun --jobid={{job_id}} --pty /bin/bash`
