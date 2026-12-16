# sacctmgr

## English introduction

> View, setup, and manage Slurm accounts.
> More information: <https://slurm.schedmd.com/sacctmgr.html>.

## 中文介绍

> 查看、配置、管理 Slurm 账户。
> 更多信息：<https://slurm.schedmd.com/sacctmgr.html>.

## Command examples

- EN: Show current configuration:

`sacctmgr show configuration`

- 中文：显示现有配置：

`sacctmgr show configuration`

- EN: Add a cluster to the slurm database:

`sacctmgr add cluster {{cluster_name}}`

- 中文：向 Slurm 数据库添加集群：

`sacctmgr add cluster {{集群名}}`

- EN: Add an account to the slurm database:

`sacctmgr add account {{account_name}} cluster={{cluster_of_account}}`

- 中文：向 Slurm 数据库添加账户：

`sacctmgr add account {{账户名}} cluster={{账户所在集群}}`

- EN: Show details of user/association/cluster/account using a specific format:

`sacctmgr show {{user|association|cluster|account}} format="Account%10" format="GrpTRES%30"`

- 中文：以指定格式显示用户、账户资源关联、集群、账户的详细信息：

`sacctmgr show {{user|association|cluster|account}} format="Accout%10" format="GrpTRES%30"`
