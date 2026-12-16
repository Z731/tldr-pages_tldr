# sbatch

## English introduction

> Submit a batch job to the SLURM scheduler.
> More information: <https://manned.org/sbatch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Submit a batch job:

`sbatch {{path/to/job.sh}}`

- EN (no matching Chinese example): Submit a batch job with a custom name:

`sbatch --job-name={{myjob}} {{path/to/job.sh}}`

- EN (no matching Chinese example): Submit a batch job with a time limit of 30 minutes:

`sbatch --time={{00:30:00}} {{path/to/job.sh}}`

- EN (no matching Chinese example): Submit a job and request multiple nodes:

`sbatch --nodes={{3}} {{path/to/job.sh}}`
