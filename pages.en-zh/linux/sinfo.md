# sinfo

## English introduction

> View information about Slurm nodes and partitions.
> See also `squeue` and `sbatch`, which are also part of the Slurm workload manager.
> More information: <https://slurm.schedmd.com/sinfo.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show a quick summary overview of the cluster:

`sinfo --summarize`

- EN (no matching Chinese example): View the detailed status of all partitions across the entire cluster:

`sinfo`

- EN (no matching Chinese example): View the detailed status of a specific partition:

`sinfo --partition {{partition_name}}`

- EN (no matching Chinese example): View information about idle nodes:

`sinfo --states {{idle}}`

- EN (no matching Chinese example): Summarise dead nodes:

`sinfo --dead`

- EN (no matching Chinese example): List dead nodes and the reasons why:

`sinfo --list-reasons`
